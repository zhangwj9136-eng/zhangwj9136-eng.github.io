# 【折腾笔记】VPS IPv4 被墙续篇：零成本启用原生 IPv6 搭建 Hysteria2 满血复活全指南

<img src="ipv6-hy2-cover.jpg" alt="IPv6搭配Hysteria2复活封面图" width="100%">

在上一篇《VPS IP 被墙先别扔！零成本套用 Cloudflare CDN“复活”并跑满 4K 实战全记录》中，我们通过小黄云成功救活了 `3x-ui` 面板。但免费版 CDN 仅支持 WS、gRPC 等有限的 TCP/HTTP 协议，晚高峰依然有吞吐瓶颈，更无法转发高性能的 UDP 协议。

其实只要你的服务器自带 **原生 IPv6**，完全不需要花钱找服务商换 IPv4。最高效、零成本的方案是：**激活 VPS 原生 IPv6 ➔ 添加 Cloudflare 灰云 AAAA 解析 ➔ 在现有 `3x-ui` 中复用证书部署 Hysteria2 ➔ 开启 IPv6 端口跳跃防限速**。保留原有的 IPv4 小黄云做面板管理与保底，让 IPv6 承担主力高速流量，真正实现满血复活！

本篇作为《VPS 折腾全指南》的进阶实战篇，带你基于现有的 `3x-ui` 面板无痛加装 IPv6 + Hysteria2 高速通道。

---

## 一、 确认并激活 VPS 的原生 IPv6（前置必做）

国内的 IP 阻断只针对 IPv4 地址，而 VPS 分配的 IPv6 地址拥有独立路由且完全通畅。先通过上一篇配置好的 SSH 代理（或 VPS 后台自带的 VNC 网页终端）连上服务器，测试 IPv6 出站是否正常：

```bash
curl -6 ip.sb
```

1. **正常通畅：** 终端直接返回一串形如 `2607:f130:xxxx::xxxx` 的 IPv6 地址，复制保存好这串地址，直接进入下一步。
2. **提示 `Network is unreachable` 或无输出：**
   - **检查商家后台：** 登录 VPS 控制面板（如 CloudCone / RackNerd 等后台的 `Networking` 页面），确认已点击分配并启用了 IPv6 地址（部分商家启用后需在后台重启一次服务器生效）。
   - **检查系统内核：** 执行以下命令确保系统未禁用 IPv6：
```bash
sysctl -w net.ipv6.conf.all.disable_ipv6=0
sysctl -w net.ipv6.conf.default.disable_ipv6=0
```

---

## 二、 配置 Cloudflare IPv6 解析（必须关闭小黄云！）

解析配置是新手最容易踩坑的地方——Cloudflare 免费版 CDN **不支持转发 Hysteria2 依赖的 UDP 流量**，因此必须让域名直接解析到源站 IPv6：

1. **进入 DNS 控制台：** 登录 Cloudflare 账号 ➔ 选择你的域名 ➔ 左侧菜单点击 **DNS -> 记录** ➔ 点击 **添加记录**。
2. **添加 AAAA 记录：**
   - **类型：** `AAAA`
   - **名称：** 填一个专门用于高速直连的子域名前缀（例如 `hy2`，完整域名即为 `hy2.example.com`）
   - **IPv6 地址：** 粘贴第一步获取到的 VPS 原生 IPv6 地址。
   - **代理状态（关键！）：** **务必点灭小黄云，保持灰色“仅 DNS (DNS Only)”状态**（你原来登录 `3x-ui` 面板的域名继续保持橙色小黄云，两者双栈分工、互不干扰）。

---

## 三、 在现有 `3x-ui` 中复用证书并新增 Hysteria2 节点

由于 `3x-ui` 面板已经安装好，无需部署任何独立服务端，直接调用面板内置的 Hysteria2 协议即可：

### 1. 确认或补签 TLS 证书
Hysteria2 强制要求启用 TLS 加密，且证书必须覆盖刚才新建的 `hy2.example.com`：
- **情况 A（已签发泛域名证书）：** 如果你之前申请的是 `*.example.com` 泛域名证书，**无需任何额外操作**，直接看第 2 步。
- **情况 B（补签证书）：** 如果之前只申请了单域名证书，在 SSH 终端输入 `x-ui` 调出菜单 ➔ 选择 **SSL 证书管理 -> Cloudflare SSL 证书** ➔ 填入 Cloudflare 邮箱与 API Token，直接签发一张 `*.example.com` 泛域名证书，面板会自动将其绑定为全局默认证书。

### 2. 添加 Hysteria2 入站规则
通过原来的小黄云地址登录 `3x-ui` 面板 ➔ 左侧点击 **入站列表 -> 添加入站**，按以下参数填写：

- **备注：** `HY2-IPv6直连`
- **协议：** `hysteria2`
- **监听 IP：** 留空（留空默认同时监听 `0.0.0.0` 与 `::` 双栈，直接支持 IPv6 入站）
- **端口：** 填写 `30000 ~ 55000` 之间的高位冷门 UDP 端口（例如 `38888`）
- **认证密码：** 保持面板默认生成的随机高强度密码
- **伪装 (Masquerade)：** 选择 `proxy`，目标地址填 `https://www.bing.com`（完美抗主动探测）
- **TLS 设置：** 开启 ➔ 展开证书栏，直接点击 **“设置面板证书（Set Cert from Panel）”** 按钮一键填入路径
- **域名 (SNI)：** 填写关闭小黄云的直连域名 `hy2.example.com`

点击 **创建** 保存后，如果服务器开启了 `ufw` 防火墙，记得放行对应的 UDP 端口：

```bash
ufw allow 38888/udp
```

---

## 四、 进阶优化：配置 IPv6 端口跳跃防晚高峰限速

部分地区的电信和移动宽带会对长时间、大流量的单一 UDP 端口进行晚高峰限速（QoS）。在现有配置基础上，只需加一条 `ip6tables` 转发规则，就能让客户端在 `30000 ~ 40000` 端口之间随机跳跃，彻底规避单端口限速：

```bash
# 1. 查看公网网卡名称（通常为 eth0 或 ens3）
ip a

# 2. 添加 IPv6 UDP 端口跳跃规则（将 eth0 替换为你的实际网卡名）
ip6tables -t nat -A PREROUTING -i eth0 -p udp --dport 30000:40000 -j REDIRECT --to-ports 38888

# 3. 持久化保存规则，防止重启 VPS 后失效
apt install iptables-persistent -y
netfilter-persistent save
```

*(注：客户端开启端口跳跃时，只需将节点端口从 `38888` 修改为 `30000-40000` 即可生效。)*

---

## 五、 客户端导入与 2 个高频排障点

在 `3x-ui` 入站列表点击新节点的二维码或分享链接，导入到 `v2rayN`、`Shadowrocket`（小火箭）或 `Clash Verge` 即可起飞。如果遇到连接超时，99% 是以下两个本地设置问题：

1. **客户端默认未开启 IPv6 支持（最常见！）：**
   - **Shadowrocket（小火箭）：** 打开右下角 **设置 -> 路由 / 底层传输** ➔ 开启 **IPv6 支持**。
   - **v2rayN / Clash Verge：** 在软件设置或覆写配置中开启 **`ipv6: true`**，否则客户端会忽略 `AAAA` 记录导致握手失败。
2. **本地网络环境没有公网 IPv6：**
   - 手机关闭 Wi-Fi 走 4G/5G 流量默认自带原生 IPv6；家用宽带如果访问 `test-ipv6.com` 检测无 IPv6，登录光猫或路由器后台，在网络设置中打开 **IPv6（DHCPv6 / SLAAC）** 即可。

---

*折腾不止，生命不息。保留小黄云面板管理，利用原生 IPv6 直连 Hysteria2，一分钱不花就能让被墙的 VPS 发挥出比被墙前更强的网络性能！*
