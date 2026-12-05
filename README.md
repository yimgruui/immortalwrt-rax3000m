# ImmortalWrt for CMCC RAX3000M (NAND)

[![build](https://github.com/yimgruui/immortalwrt-rax3000m/actions/workflows/build.yml/badge.svg?branch=main)](https://github.com/yimgruui/immortalwrt-rax3000m/actions/workflows/build.yml)
[![release](https://img.shields.io/github/v/release/yimgruui/immortalwrt-rax3000m?label=release)](https://github.com/yimgruui/immortalwrt-rax3000m/releases)

在 ImmortalWrt 25.12 基座上维护一台 **CMCC RAX3000M（NAND 版）** 的固件：
nginx 代替 uhttpd、自带反向代理与设备密钥管理、mihomo 透明代理，构建过程可复现。

> **只适用于 NAND 版。** eMMC 版（`cmcc_rax3000m-emmc`）不能刷，会变砖。

## 目录

- [适用范围](#适用范围)
- [硬件与基座](#硬件与基座)
- [特性](#特性)
- [快速开始](#快速开始)
- [Web 栈](#web-栈)
- [反向代理](#反向代理)
- [DNS 与去广告](#dns-与去广告)
- [SSH 与设备密钥](#ssh-与设备密钥)
- [目录结构](#目录结构)
- [构建与发布](#构建与发布)
- [加一台设备](#加一台设备)
- [校验](#校验)
- [升级与回滚](#升级与回滚)
- [排障](#排障)
- [安全建议](#安全建议)
- [许可](#许可)

## 适用范围

这个仓库是一套**个人自用的固件构建模板**，不是面向所有路由器的通用发行版：

- 设备相关的东西集中在 `devices/<id>/`，加设备只加目录，不改 workflow；
- 配置由 `features/*.configfrag` 分层拼出来，仓库不保存 `.config`；
- 上游基座、外部包、预置二进制都钉 commit / 版本 + SHA256，构建可复现；
- 产物只包含 `mediatek/filogic` 的 RAX3000M NAND 镜像。

## 硬件与基座

| 项 | 值 |
|---|---|
| 设备 | 中国移动 RAX3000M（NAND 版） |
| SoC | MediaTek MT7981B（ARMv8，aarch64） |
| 内存 | 512MB（实测约 484MiB 可用） |
| 存储 | 128MB NAND（overlay 约 54MB） |
| 无线 | MT7981 私有驱动 `mt_wifi`，带 HNAT / WARP 硬件加速 |
| 基座 | [`chasey-dev/immortalwrt-mt798x-rebase`](https://github.com/chasey-dev/immortalwrt-mt798x-rebase) `25.12` |
| 目标 | `mediatek/filogic`，profile `cmcc_rax3000m` |
| 管理地址 | 由 `devices/<id>/device.conf` 的 `LAN_IP` 注入，首次开机后可在 LuCI 修改 |

内核为 6.12 系列。固件同时提供 sysupgrade 与 initramfs recovery 两种镜像。

## 特性

| 项 | 说明 |
|---|---|
| Web 服务 | nginx（无 uhttpd）；80 端口 301 跳到 443，LuCI 走 https |
| 反向代理 | `luci-app-nginx-proxy`：域名/端口 → 内网服务，支持 TLS、WebSocket、Basic Auth、WAN 放行 |
| 自愈 | `nginx-guard` 开机探测本机 80，配置坏了自动清理反代配置并重启 nginx |
| DNS / 去广告 | nikki（mihomo）默认 fake-ip，`category-ads-all` + `adblock` 规则 REJECT |
| SSH | 不预置全局公钥；`luci-app-device-key` 在设备上生成、一次性领取专属密钥 |
| 预置二进制 | pcdn-detect、geoip/geosite，版本与 SHA256 全部钉死 |
| 主题 | argon，登录背景已替换 |
| 语言 | 简体中文随 LuCI 自动切换 |
| 产物 | sysupgrade / recovery 镜像 + `sha256sums` + `build-manifest.json` + `release-notes.md` |

## 快速开始

### 1. 下载并校验

从 [Releases](https://github.com/yimgruui/immortalwrt-rax3000m/releases) 下载：

- `*squashfs-sysupgrade.itb`：正常升级/刷写；
- `*initramfs-recovery.itb`：系统起不来时从 U-Boot 恢复；
- `sha256sums`：校验两个镜像。

```sh
sha256sum -c sha256sums
```

### 2. 刷写

1. 只确认设备是 **RAX3000M NAND 版**；
2. 进入 LuCI → 系统 → 备份/升级 → 刷写 `*squashfs-sysupgrade.itb`；
3. 想保留现有配置就不要勾「不保留配置」；跨大版本或换过 Web 栈时建议不保留；
4. 刷完等待 2–3 分钟，设备会重启。

系统起不来时，用 `*initramfs-recovery.itb` 从 U-Boot 恢复，再刷 sysupgrade。

### 3. 首次开机

- 网线接 LAN 口，浏览器打开 `http://<LAN_IP>/`；
- 80 会 **301 跳到 `https://<LAN_IP>/`**，443 使用 nginx-util 的自签证书，浏览器首次会提示不受信任，确认继续即可；
- LuCI 用户名 `root`，镜像默认密码为空；**登录后第一件事是设置 root 密码**；
- 需要 SSH 时，dropbear 在 **2222** 端口；先到「系统 → 管理权 → 设备 SSH 密钥」生成并领取专属私钥，确认能登录后再考虑关闭密码登录；
- 需要 IPv6 域名解析时，先看 [DNS 与去广告](#dns-与去广告) 里的 `fake_ip6_range` 说明，再决定是否显式设置。

## Web 栈

- `scripts/patch-feeds.sh` 在 `feeds install` 之后把 `luci-light` 的 `+uhttpd` 换成 `+nginx-mod-luci`，并删除 `+uhttpd-mod-ubus`；改完带正反断言，上游结构一变就构建失败，不会悄悄把 uhttpd 装回来。
- `nginx-mod-luci` 自动选中 `nginx-ssl`，并拉入 `uwsgi` / `uwsgi-luci-support` / `nginx-mod-ubus`。
- **80 一律 301 跳到 https**：由 `packages/local/web-stack-files` 的 `/etc/nginx/conf.d/luci-http.conf` 提供：

  ```nginx
  server {
      listen 80 default_server;
      listen [::]:80 default_server;
      server_name _;
      return 301 https://$host$request_uri;
  }
  ```

  想改回 80 明文访问 LuCI，把 `return 301 ...` 换成 `include /etc/nginx/conf.d/luci.locations;`。
- 443 保留 nginx-util 的自签 server；要正式证书用 acme（`/etc/ssl/acme/*.crt`），或在反代插件里上传证书后给站点勾选 TLS。

### 开机自愈

`/etc/init.d/nginx-guard` 在启动约 25 秒后探测 `http://127.0.0.1/`：

- 没响应：先重启 nginx；
- 配置语法坏了：清空 `conf.d/proxy.d`（必要时恢复 `/etc/nginx-proxy/last-good`）再重启；
- 目标是把「反代配置写坏导致 LuCI 打不开」的影响限制在反代本身。

## 反向代理

菜单：**服务 → Nginx Reverse Proxy**，插件仓库见 [`luci-app-nginx-proxy`](https://github.com/yimgruui/luci-app-nginx-proxy)。

- 每条规则 = 域名 / 监听端口 → 内网 `host:port`，可选 TLS、WebSocket、Basic Auth、是否放行 WAN；
- 只写 `/etc/nginx/conf.d/proxy.d/*.conf`，不碰 `uci.conf` / `luci.locations`，改坏也只影响反代；
- 应用时先渲染到临时目录，`nginx -t -c /etc/nginx/uci.conf` 通过才替换，失败自动回滚上一版；
- 「额外指令」可逐行插入 `location` 的 nginx 指令，写错由 `nginx -t` 拦下并整份回滚。

## DNS 与去广告

DNS 与去广告都由 nikki 承担，**镜像不修改 nikki 的任何设置**：

```
客户端 → :53（nft 劫持到 1053）→ mihomo(fake-ip) → DIRECT / 代理
                                         └─ category-ads-all / adblock → REJECT
```

- 换上传的配置文件即可在「纯拦截（`MATCH,DIRECT`）」与「带节点」之间切换；
- 广告在连接层被 REJECT，IPv4 / IPv6 都拦；
- dnsmasq 仍负责 DHCP 与 `.lan` 本地域名，客户端查询先被 nft 劫持到 mihomo。

**IPv6 提示**：是否需要 AAAA 假地址取决于 nikki 的 fake-ip 配置。先确认当前值：

```sh
uci get nikki.mixin.fake_ip6_range   # 常见默认 fc00::/18
```

如果为空、或客户端有 IPv6 地址但域名解析不到 v6，可显式设置后重启：

```sh
uci set nikki.mixin.fake_ip6_range='fc00::/18'
uci commit nikki && /etc/init.d/nikki restart
```

之后 AAAA 返回 `fc00::x`，连接照旧进 tproxy 按规则走。

## SSH 与设备密钥

镜像不预置任何全局公钥，dropbear 在 **2222** 端口，默认允许 root 密码登录。首次登录后：

1. 到「系统 → 管理权 → 设备 SSH 密钥」；
2. 「生成新密钥对」→ 输入 root 密码，路由器本地用 `ssh-keygen` 生成 ed25519；
3. 「显示一次私钥」→ 再输一次 root 密码，页面显示私钥，**同时设备上的私钥被删除**；
4. 保存到本地并 `chmod 600`，按页面给出的命令登录（端口以页面显示为准）。

确认专属密钥能登录后，再关闭密码登录：

```sh
uci set dropbear.@dropbear[0].PasswordAuth='off'
uci commit dropbear
/etc/init.d/dropbear restart
```

安全边界：

- 不自动生成，必须人工触发；私钥只存在 `/tmp/device-key`（tmpfs），领取即删；
- 生成 / 领取 / 吊销 / 改公钥都需要重新验证 root 密码；
- 设备长期只留公钥；插件写入 `authorized_keys` 的行带 `device-key@` 注释，吊销只删这些行，手动粘贴的公钥不受影响；
- 私钥领走就没了，丢了只能重新生成。

保留配置升级会带上 `/etc/dropbear/authorized_keys` 与 `/etc/device-key`，密钥不用重新生成；只有 `sysupgrade -n` 或手动吊销才需要重来。

## 目录结构

```
devices/<id>/device.conf   机型、基座、三元组、产物目录、体积上限、LAN_IP
devices/<id>/series        该设备的特性片段顺序
features/*.configfrag      跨设备共享的配置片段（标准 .config 语法）
packages/local/            自维护包（pcdn 预置、nginx 静态配置、反代、设备密钥页、主题）
scripts/                   genconfig / prepare / patch-feeds / fixups / fetch-assets / verify
locks/                     external.lock（外部包 commit） + cores.lock（二进制版本 / SHA256）
tools/                     bump-external / retry-build / prune-runs
```

设计约束：

- 设备相关的一切都在 `devices/<id>/`，加设备 = 加目录；
- 仓库不存 `.config`，每次由 `scripts/genconfig.py` 从片段合成；
- 外部包与二进制全部钉 commit / 版本 + SHA256，构建可复现；
- 默认 LAN 地址由 `device.conf` 的 `LAN_IP` 注入，不在脚本里硬编码。

## 构建与发布

### GitHub Actions

```bash
gh workflow run build.yml                          # 全部设备
gh workflow run build.yml -f device=rax3000m-nand  # 单设备
gh workflow run build.yml -f base_commit=<sha>     # 复现历史构建
gh workflow run build.yml -f clean_build=true      # 不用缓存
```

- 改动命中 `devices/**`、`features/**`、`packages/**`、`locks/**`、`scripts/**`、workflow 时自动构建；
- 只有 `main` 分支会创建 Release（每设备保留最新 3 个），其他分支只上传 artifact；
- `bump-external` 每天 01:00 检查上游包与基座，有更新就提交并派发构建。

产物（artifact `firmware-<device>`）包含两个镜像与 `sha256sums`、`build-manifest.json`、`release-notes.md`。

### 本地构建

需要一个能编译 OpenWrt 的 Linux 环境（建议 4 核 / 8GB 内存 / 30GB 磁盘）：

```bash
git clone https://github.com/yimgruui/immortalwrt-rax3000m.git
cd immortalwrt-rax3000m

bash scripts/fetch-assets.sh
bash scripts/prepare.sh --device devices/rax3000m-nand
python3 scripts/genconfig.py \
  --device devices/rax3000m-nand \
  --features-dir features \
  --out openwrt/.config \
  --expected build-artifacts/expected-packages.txt \
  --forbidden build-artifacts/forbidden-packages.txt

cd openwrt
make defconfig
make download -j8
make -j"$(nproc)"
```

产物在 `openwrt/bin/targets/mediatek/filogic/`。

## 加一台设备

```bash
mkdir -p devices/my-router
cp devices/rax3000m-nand/device.conf devices/my-router/
cp devices/rax3000m-nand/series      devices/my-router/
# 改 DEVICE_TARGET / DEVICE_SUBTARGET / DEVICE_PROFILE / BIN_DIR / UPSTREAM_* / SIZE_MAX_MB / LAN_IP
```

不用改 workflow：`plan` job 用 `scripts/devices.py --matrix` 扫描 `devices/*/device.conf`，每台设备一个独立 build job、独立缓存、独立产物。

> 预置二进制目前只有 aarch64 资产（`pcdn-detect`）。换 armv7 / mips 设备时，要在
> `scripts/fetch-assets.sh` 里按 `DEVICE_ARCH` 选 release 资产，并同步 `locks/cores.lock` 的 SHA256。

## 校验

1. `check-config`：片段里的 `CONFIG_PACKAGE_x=y` 必须真出现在 `.config`（`make defconfig` 会静默丢弃不存在的包），同时校验设备三元组，并确认 `forbidden-packages.txt` 里的包（如 `uhttpd`）没被依赖拉回来；
2. `check-coverage`：`packages/local/*` 下有 `Makefile` 的包必须都被启用；
3. `check-image`：从设备模板推产物目录与体积上限，用 `*.manifest` 反查必需包、确认禁用包不在，生成 `sha256sums` / `build-manifest.json` / `release-notes.md`。

## 升级与回滚

- 同设备、同分区布局的 sysupgrade 可以直接刷；保留配置会带上 `/etc/config`、`/etc/dropbear/authorized_keys`、`/etc/device-key`、`/etc/nginx-proxy` 等；
- 跨大版本、换 Web 栈或改过防火墙/网络结构时，建议先备份，再决定是否保留配置；
- 升级后如果 LuCI 打不开，先看 `logread | grep nginx-guard`，再尝试 `http://<LAN_IP>/`；
- 系统完全起不来时用 initramfs recovery，从 U-Boot 重新刷入 sysupgrade。

## 排障

| 现象 | 处理 |
|---|---|
| `check-config` 报缺包 | 包名在上游变了，或外部包没克隆成功 → 更新 `locks/external.lock` |
| `check-config` 报禁用包被启用 | 有别的包依赖 uhttpd → 找出依赖或加进 `patch-feeds.sh` |
| `luci-light 依赖改写失败` | 上游结构变了，按报错更新 `scripts/patch-feeds.sh` |
| 刷机后 LuCI 打不开 | 先试 `http://<LAN_IP>/`；再看 `logread \| grep nginx-guard` |
| `check-coverage` 报未启用 | 新建了 `packages/local/` 包但忘了在片段里 `=y` |
| 构建失败 | 下载 `failure-<device>` 工件（`build.log`、`logs/**`、产物） |
| 疑似缓存问题 | 手动触发时勾 `clean_build` |
| `base_commit` 取不到 | 该 SHA 已被上游 rebase 清理，用 `build-manifest.json` 里可用的 SHA |
| 80 一直跳 https | 设计如此；要改回明文见 [Web 栈](#web-栈) |

## 安全建议

- 首次登录立即设置强 root 密码；
- 生成并验证专属 SSH 密钥后，关闭 dropbear 密码登录；
- 不要把 LuCI 直接暴露到公网；必须暴露时至少加一层认证；
- 反代规则只放行真正需要的端口，「允许公网访问」只做防火墙放行，不做访问控制；
- 定期更新基座与外部包，关注 `bump-external` 的提交与构建结果。

## 许可

构建脚本与本地包以 MIT 发布；各上游组件遵循其自身许可（ImmortalWrt、OpenWrt、LuCI、mihomo 等）。
