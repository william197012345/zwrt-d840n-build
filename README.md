# ZWRT 云编译仓库（创维 SK-D840N / SK-D847N，ZX279133）

在 GitHub Actions 里按需编译 **fxfall/ZWRT（ImmortalWrt 25.12 + Linux 7.3，target `zte` / 子目标 `zx279133`）** 固件，
机型选 `skyworth_sk-d840n` 或 `skyworth_sk-d847n`，插件在跑之前自己勾。

先说清一件事：`D:\doubao\d840n\README_zh.md` 那份是 **ZX279133-Bootloader**（boot0/SPL/TF-A/U-Boot，出的是 2 MiB `bootloader.bin`），
跟插件没有关系。PassWall / OpenClash 是 **固件层** 的东西，所以这套工作流编译的是 ZWRT 固件（`kernel1` + UBI rootfs），
和 bootloader 是两条独立的线：bootloader 已经就位就不用再动它，只往 `kernel1` 和 `ubi` 分区刷固件。

> **固件默认网络与账号**：首启默认 `LAN1 = WAN`（DHCP 客户端）、`LAN2 / LAN3 / LAN4 = LAN`（桥接在 `br-lan`），
> LAN 地址 `192.168.2.1/24`，LuCI / SSH 用户名 `root`，密码 `root`。
> 由 `files/etc/uci-defaults/99-zz-zx279133-defaults` 在首次启动时写入，后续可自行在 LuCI 修改。

---

## 一、这里有什么

```
.
├── .github/workflows/build.yml        # 工作流本体（手动触发 / 可选定时）
├── configs/
│   ├── base.config                    # 所有编译都带的基础项（平台、squashfs、ccache、中文界面）
│   └── plugins/
│       ├── passwall-core.config       # PassWall 标准档：仅 Sing-Box 内核 / SmartDNS（不含 Xray、haproxy）
│       ├── passwall-full.config       # PassWall 全档增量：Hysteria2 / ShadowTLS / Brook
│       ├── openclash.config           # OpenClash（含 ruby 依赖）
│       ├── istore.config              # iStore 软件中心
│       ├── adguardhome.config         # AdGuard Home
│       ├── zerotier.config            # ZeroTier
│       ├── upnp-wol-ddns.config       # UPnP / 网络唤醒 / DDNS(Cloudflare)
│       ├── diskman.config             # DiskMan 磁盘管理
│       └── diag-tools.config          # ttyd 网页终端 + iperf3 / tcpdump / htop
├── packages/
│   └── openclash-core-meta/
│       └── Makefile                   # 预编译 Clash.Meta(mihomo) aarch64 核心小包定义
└── scripts/
    ├── gen-config.sh                  # 机型 + 勾选 → .config 种子 + 期望包清单
    └── verify-config.sh              # defconfig 后逐项断言，被裁掉就停
```

> OpenClash 默认只装界面、不包含 mihomo/Clash.Meta 核心（原版首次启动要从 GitHub 在线下载，网络差会失败）。
> 勾选 OpenClash 时工作流会把 `packages/openclash-core-meta/Makefile` 注入源码树，编译期从 OpenClash 官方
> `core` 分支下载 `clash-linux-arm64.tar.gz`（约 13MB，静态二进制）并装到 `/etc/openclash/core/clash_meta`，
> 随固件一起刷入，开机即用、无需路由器联网下核心。

两个设计取舍，都是踩过坑之后的：

- **不 fork 上游源码。** 仓库里只有配置和工作流，编译时 `git clone --depth=1 -b next fxfall/ZWRT`。
  上游天天变，fork 只会让你天天解冲突。
- **不允许「静默缺插件」。** `make defconfig` 会因为依赖缺失把包悄悄改成 `n`，编出来的固件看着成功、进系统找不到插件。
  所以 `gen-config.sh` 写出期望清单，`verify-config.sh` 逐项比对，少一项就 `::error::` 中止。

---

## 二、一次性准备（3 分钟）

1. GitHub 新建一个仓库，比如 `zwrt-d840n-build`（Public / Private 都行；Private 走你自己的 Actions 分钟数）。
2. 把本目录的**全部内容**（含隐藏的 `.github/`）上传上去。网页端拖拽上传时注意别漏 `.github`，
   或用命令行：
   ```bash
   git init && git add -A && git commit -m "zwrt d840n cloud build"
   git branch -M main
   git remote add origin git@github.com:<你的用户名>/zwrt-d840n-build.git
   git push -u origin main
   ```
3. 仓库 → **Settings → Actions → General → Workflow permissions** 选 **Read and write permissions**
   （发 Release 需要；不发就无所谓）。

依赖、工具链、feeds 全部由工作流自己装，本地什么都不用准备。

---

## 三、跑一次

仓库 → **Actions** → 左侧 **Build ZWRT Firmware** → **Run workflow** → 勾选插件 → 运行。

首次 60~100 分钟（全量工具链 + ccache 冷启动），之后命中缓存 15~30 分钟。

### 编 SK-D847N（插件与 SK-D840N 完全同款）

1. Actions → **Build ZWRT Firmware** → **Run workflow**。
2. `device` 下拉选 **`skyworth_sk-d847n`**，其余**什么都不用改**——默认值就是上次 SK-D840N 成功那套：
   `passwall=standard`、`openclash=✓`、`diskman=✓`、`upnp_wol_ddns=✓`、`diag_tools=✓`、`initramfs=✓`、`publish_release=✓`。
3. 点 **Run workflow**。D847N 若没命中缓存会从零编译约 80~95 分钟；缓存恢复键带通用前缀 `zwrt-`，
   能复用 D840N 的 dl 下载缓存和 ccache，通常更快。
4. 产物文件名是 `zwrt-zte-zx279133-skyworth_sk-d847n-*`，Release tag 为 `skyworth-sk-d847n-<日期>-<sha>-r<次数>`。

> 说明：SK-D847N 板级定义（`skyworth_sk-d847n.mk`）会自动附带 Wi-Fi 6 相关包（`kmod-mt7915e`、
> `kmod-mt7916-firmware`、`wpad-openssl`、`zte-wlan-caldata` 等），其余插件和刷机方式与 D840N 一致。

| 输入 | 默认 | 说明 |
|---|---|---|
| `device` | `skyworth_sk-d840n` | 机型。下拉里已包含 **`skyworth_sk-d847n`**，还有 D841N / F7005MV3 / HX5-9saLite / SG350H / G7615V2，同 target 都能编 |
| `passwall` | `standard` | `none` / `standard`（仅 Sing-Box 内核 + SmartDNS，不打包 Xray）/ `full`（再加 Hysteria2、ShadowTLS、Brook）；负载均衡用的 haproxy 默认关闭 |
| `openclash` | `true` | 集成 OpenClash（ruby 依赖，+15MB 左右；内置 Clash.Meta 核心约 13MB，不用联网下核心） |
| `istore` | `false` | iStore 软件中心（自动注入 linkease/istore 源） |
| `adguardhome` | `false` | AdGuard Home，要和 dnsmasq 让出 53 端口 |
| `zerotier` | `false` | ZeroTier 异地组网 |
| `upnp_wol_ddns` | `true` | UPnP 映射 + 网络唤醒 + DDNS(Cloudflare) |
| `diskman` | `true` | DiskMan（USB 硬盘分区 / 格式化 / SMART） |
| `diag_tools` | `true` | ttyd 网页终端 + iperf3 / tcpdump / htop / nano |
| `initramfs` | `true` | 同时出 `initramfs.itb`（首刷 TFTP 引导、救砖都靠它） |
| `extra_packages` | 空 | 自由追加，空格分隔，如 `luci-app-mosdns kmod-usb-net-rndis`；前缀 `!` 表示强制排除 |
| `source_ref` | `next` | 想钉死版本就填 commit 短哈希 |
| `publish_release` | `true` | 关掉就只在 Actions 里留 artifact |

**体积 / 内存的实话**：D840N / D847N 都是 512MB 内存、196MB UBI 根分区，容量不是问题，内存才是。
PassWall 全套约吃 80~150MB，OpenClash(mihomo) 约 150~250MB —— 两个都编进去没问题，但**实际只启用一个**，
同时开会互抢 nftables 和 53 端口，还会把内存吃满。日常建议：`passwall=standard` + `openclash=false`。

---

## 四、产物与刷机

Release（或 Actions artifact）里会有：

| 文件 | 用途 |
|---|---|
| `zwrt-zte-zx279133-skyworth_sk-d840n-squashfs-sysupgrade.bin` | D840N 正式固件，`sysupgrade` 用 |
| `zwrt-zte-zx279133-skyworth_sk-d847n-squashfs-sysupgrade.bin` | D847N 正式固件，`sysupgrade` 用 |
| `zwrt-zte-zx279133-skyworth_sk-d840n-initramfs.itb`（D847N 同名替换） | 内存版，TFTP 引导验证 / 救砖 |
| `sha256sums` | 校验，刷之前先对一遍 |
| `*.manifest` | 固件里到底装了哪些包（核对插件是否真的进去了） |
| `config.buildinfo` / `profiles.json` | 本次完整配置，便于复现 |

D840N / D847N 首刷（原厂 `zxboot` 还在、串口可用）：

```text
# U-Boot 里
setenv ipaddr 192.168.1.1
setenv serverip 192.168.1.101          # 和你 PC 静态 IP 一致
tftpboot 0x88000000 zwrt-...-initramfs.itb
bootm 0x88000000#conf@133              # 不带 #conf@133 会报 Wrong Image Format
```

进内存版系统后确认网口 / 光口都能起来，再 `sysupgrade -n` 刷正式固件（`scp` 推到 `/tmp` 或网页上传）。
之后升级只推 `sysupgrade.bin`，**不要**带 `-F` 乱刷分区表；`bootloader` 分区不要动。

---

## 五、出问题先看这几条

| 症状 | 原因 / 处理 |
|---|---|
| `verify-config.sh` 报某包被裁掉 | 包名不在当前 feeds，或依赖在当前 target 不提供（无 Wi-Fi 机型选 Wi-Fi 相关包必挂）。用 `./scripts/feeds list -n \| grep 名字` 对上真名 |
| `make download` 失败 | 上游源偶尔 403/超时，工作流已经带 3 次重试；持续失败就重跑一次，`dl/` 有缓存会跳过已下的 |
| shadowsocks-rust 编译卡死 | 上游 Rust 工件站 404。脚本已默认关闭它，SS 协议走 Sing-Box 内核一样能用 |
| iStore 编出来没有 | 走 `package/feeds` 符号链接会被 defconfig 裁掉，工作流已改成拷进 `package/istore-local/`；另外 `xz-utils` 必须显式选上 |
| Release 403 / 不发布 | Settings → Actions → General → Workflow permissions 改成 Read and write |
| 编译 6 小时超时 | 同时勾了 OpenClash + 全档 PassWall。分开编，或先跑一次攒 ccache |

---

## 六、改成你要的样子

- **只加几个包**：不改代码，跑的时候在 `extra_packages` 里写包名即可。
- **固化一套常用组合**：新建 `configs/plugins/my-set.config`，在 `scripts/gen-config.sh` 里加一个和
  `frag xxx.config` 同款的开关，再在 `build.yml` 加一个 `type: boolean` 输入。
- **加新机型**：`device` 下拉里加一行 slug（就是上游 `target/linux/zte/image/boards/**/<slug>.mk` 的文件名），
  或者在 `scripts/gen-config.sh` 的 `KNOWN_DEVICES` 里补上，避免走「未知机型」分支。
- **更新 Clash.Meta 核心**：上游核心更新后，在 GitHub `vernesong/OpenClash` 的 `core` 分支
  `master/meta/checksums.txt` 里找到 `clash-linux-arm64.tar.gz` 的新 hash，同时改
  `packages/openclash-core-meta/Makefile` 的 `PKG_VERSION` 和 `PKG_HASH`；
  也可以在路由器 OpenClash 界面里手动更新核心（会覆盖 `/etc/openclash/core/clash_meta`）。
- **每周自动跟上游**：`build.yml` 里取消 `schedule` 两行注释。注意上游天天改，自动跑失败会发邮件。

## 七、本地复现同一份固件

```bash
git clone --depth=1 -b next https://github.com/fxfall/ZWRT.git zwrt && cd zwrt
./scripts/feeds update -a && ./scripts/feeds install -a
# 回到本仓库，按同样输入生成种子
INPUT_DEVICE=skyworth_sk-d840n INPUT_PASSWALL=standard bash scripts/gen-config.sh build/seed.config
cp build/seed.config zwrt/.config && cd zwrt && make defconfig
make -j$(nproc) download && make -j$(nproc)
```

产物在 `zwrt/bin/targets/zte/zx279133/`。

> 参考：上游源码 `fxfall/ZWRT`；同类自建仓库 `zlr1/zwrt-g7615v2`（G7615V2 的 12 轮踩坑记录）与 `nattsu39/ZWRT-builder`（17 机型矩阵构建），本仓库的配置拼装与断言思路来自这两处实践。
