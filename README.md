# 搬瓦工架构教程：KVM 是什么、怎么用，从零开始搭起一台能跑的 VPS

买 VPS 之前，很多朋友会卡在一个词上：KVM。

搬瓦工现在所有在售套餐都是 KVM 架构，但大多数教程要么一句话带过，要么说一堆术语看得人头晕。实际上搬瓦工架构教程里最值得搞懂的就三件事：KVM 是什么、为什么比旧架构好、以及买回来之后真正要怎么配置。这篇写完，你能从零把服务器跑起来。

---

## 什么是 KVM 架构（搬瓦工 VPS 的技术底座）

KVM，全称 Kernel-based Virtual Machine，是一种基于 Linux 内核的虚拟化技术。简单说就是：它让你在一台物理服务器上切出一块"独立小机器"，这块小机器有自己的 CPU 资源、内存、磁盘空间，不跟邻居共用。

搬瓦工早年也卖过 OpenVZ 架构的 VPS，两者最大的差别在于隔离程度：

| 对比项 | KVM 架构 | OpenVZ 架构 |
|---|---|---|
| 内核隔离 | 独立内核，自由修改 | 共享宿主机内核，限制多 |
| 自定义系统 | 可以重装任意 Linux 系统 | 系统选择受限 |
| BBR 加速 | 支持（KVM 特有能力） | 不支持 |
| 内存资源 | 独享分配，不被他人抢占 | 可能受邻居影响 |
| 常见用途 | 建站、代理、AI 部署 | 轻量共享型（已逐步淘汰）|

搬瓦工目前已全面切换到 KVM，旧的 OpenVZ 方案早就停售了。买到手的每台机器都是 KVM 架构，这一点不用额外确认。

---

## 搬瓦工套餐系列与价格一览

在做搬瓦工架构教程之前，先把套餐选对比什么都重要。机器选错了，再好的教程也白搭。

搬瓦工目前主力分四个系列，架构全是 KVM，差别主要在线路和机房：

### 常规套餐对比表

| 套餐系列 | 内存 | CPU | 硬盘 | 月流量 | 可选机房 | 价格 | 购买 |
|---|---|---|---|---|---|---|---|
| KVM 基础版 | 1GB | 2核 | 20GB SSD | 1TB | 洛杉矶/荷兰等8个机房 | $49.99/年 |  [选择此方案](https://bandwagonhost.com/aff.php?aff=80865&pid=44) |
| KVM 进阶版 | 2GB | 3核 | 40GB SSD | 2TB | 同上 | $99.99/年 |  [选择此方案](https://bandwagonhost.com/aff.php?aff=80865&pid=45) |
| CN2 GIA-E 标准 | 1GB | 2核 | 20GB SSD | 1TB | 12个机房含CN2 GIA | $169.99/年 |  [选择此方案](https://bandwagonhost.com/aff.php?aff=80865&pid=87) |
| CN2 GIA-E 进阶 | 2GB | 3核 | 40GB SSD | 2TB | 12个机房含CN2 GIA | $299.99/年 |  [选择此方案](https://bandwagonhost.com/aff.php?aff=80865&pid=88) |
| 香港 CN2 GIA | 2GB | 2核 | 40GB SSD | 500GB | 香港专线，不可迁移 | $89.99/月 |  [选择香港套餐](https://bit.ly/BandWagonhost) |

**选哪个版本？三句话定位：**

预算紧（学习或练手用）→ KVM 基础版，$49.99/年，够用；建站或需要稳定速度 → CN2 GIA-E，$169.99/年起，12 个机房可随时切换；预算宽裕、对延迟敏感 → 香港套餐，三网全程 CN2 GIA，广东方向延迟很低，就是价格贵一截。

👉 [查看搬瓦工所有当前在售套餐](https://bit.ly/BandWagonhost)

---

## 从购买到跑起来：搬瓦工架构教程完整步骤

### 第一步：注册账号并购买套餐

1. 进入搬瓦工官网（👉 [点这里直达](https://bit.ly/BandWagonhost)）
2. 右上角 Register 注册账号，填姓名、邮箱、密码，地址按实际填，支持支付宝付款
3. 选好套餐加入购物车，结算页 Promotional Code 输入框可以填优惠码，购买完成后邮件会发来 VPS 的 IP、SSH 端口和 root 密码

补充一句：购买时遇到"Out of Stock"就是该套餐暂时缺货，可以切换同系列的其他配置，或者等下次补货。

---

### 第二步：登录 KiwiVM 面板——搬瓦工的控制台

KiwiVM 是搬瓦工自研的 VPS 管理面板。买完之后在"My Services"里找到你的机器，点进去有"KiwiVM Control Panel"入口。

KiwiVM 的几个常用功能：

- **Main Controls**：开机 / 关机 / 重启，查看 IP 和 SSH 端口
- **Install new OS**：重装操作系统，选系统镜像的时候建议选带 `bbr` 后缀的，或者直接选 Ubuntu 22.04 / Debian 12，这几个现代系统自带 BBR
- **Migrate to another DC**：一键切换机房（CN2 GIA-E 套餐支持，KVM 基础套餐有限制）
- **Root Password Modification**：修改 root 密码，登录密码记不住的时候直接在这里重置

第一次进去，先在 Main Controls 确认机器是 Running 状态，把 IP 地址和 SSH 端口记下来。

---

### 第三步：安装操作系统（重要）

重装系统走 Install new OS，点进去之后有个系统列表，推荐优先选：

- **Ubuntu 22.04 LTS x86_64**（新手首选，文档多，BBR 默认支持）
- **Debian 12 x86_64**（稳定性极好，资源占用低）
- **CentOS 7 x86_64 bbr**（如果你需要 CentOS 环境）

安装前要先把 VPS Stop（关机），否则会安装失败。关机 → 选系统 → 勾选协议 → Reload，一分钟左右完成，会弹出新密码，**记下来**，不然就只能重置了。

---

### 第四步：SSH 连接 VPS

连接工具推荐：
- Windows 用 **PuTTY** 或者 **Xshell**（Xshell 免费版够用）
- Mac / Linux 直接用系统终端

连接命令（终端下）：

bash
ssh root@你的VPS_IP -p SSH端口号


搬瓦工的 SSH 端口不是默认的 22，是一个随机端口（比如 28473），在 KiwiVM 的 Main Controls 里能看到。

第一次连接会让你确认 RSA 指纹，输入 yes 回车，然后输入密码就进去了。密码输入时终端不显示字符是正常的，盲打完直接回车。

---

### 第五步：开启 BBR 加速

BBR 是谷歌开源的 TCP 拥塞控制算法，装上去之后网络吞吐量会明显提升，丢包率也会降低——特别是在晚高峰这种拥堵场景下效果最明显。

如果你选了带 `bbr` 后缀的系统，或者装了 Ubuntu 22.04 / Debian 12，BBR 大概率已经开了，用这个命令验证一下：

bash
sysctl net.ipv4.tcp_congestion_control


如果输出是 `net.ipv4.tcp_congestion_control = bbr`，说明已经在跑了。

手动开启的话（适用于没有预装的旧系统）：

bash
echo "net.core.default_qdisc=fq" >> /etc/sysctl.conf
echo "net.ipv4.tcp_congestion_control=bbr" >> /etc/sysctl.conf
sysctl -p


注意：这需要内核版本在 4.9 以上。KVM 架构可以直接改内核，这也是 KVM 比 OpenVZ 的一个实际优势所在。

---

### 第六步：一键脚本部署你的服务

到这步基本就是根据用途走了。常见用法：

**搭建 V2Ray / Xray（主流稳定选择）**

bash
bash <(curl -Ls https://raw.githubusercontent.com/233boy/Xray/install/install.sh)


按提示选协议（推荐 Vless + Reality，比旧的 Vmess 更不容易被识别），端口和 UUID 脚本会自动生成。装完会输出客户端配置，直接扫码或者复制进 V2rayN / Clash 就能用。

**搭建 WordPress / 个人网站（宝塔面板）**

bash
wget -O install.sh https://download.bt.cn/install/install_lts.sh
bash install.sh


宝塔面板装完会给个后台地址和初始密码，进去图形界面操作，安装 LNMP 套件，然后建站就很简单了。1GB 内存能跑，2GB 会舒服一些。

**部署 Docker + AI 应用**

bash
curl -fsSL https://get.docker.com | bash


装完 Docker 之后就能拉 Dify、n8n、OpenClaw 这类镜像。这个场景建议至少 2GB 内存，1GB 跑起来会比较卡。

---

## KVM 架构下的机房迁移——搬瓦工独有功能

这个功能提一下，因为用好了挺省心的。

CN2 GIA-E 套餐支持一键迁移到 12 个以上机房，包括洛杉矶 DC6 CN2 GIA-E、洛杉矶 DC9 CN2 GIA、日本软银 JPOS_1、荷兰联通 EUNL_9 等等。迁完 IP 会换，流量套餐不变。

用法：KiwiVM 面板 → Migrate to another DC → 选目标机房 → 确认迁移。

实际用下来，晚高峰速度掉的时候切一下机房有明显改善。不过要注意，迁移之后 IP 变了，客户端配置也得跟着改。KVM 基础套餐的机房迁移选项比 CN2 GIA-E 少一些，这是两个系列最实际的差距之一。

---

## 常见问题

**Q：搬瓦工只有 KVM 架构吗？还有没有 OpenVZ？**

A：对，搬瓦工现在在售套餐全部是 KVM 架构，OpenVZ 的老方案已经停售。如果你搜到有人说搬瓦工有 OpenVZ，那是很早之前的文章，现在不适用了。

**Q：KVM 套餐可以安装什么系统？**

A：Ubuntu、Debian、CentOS、Rocky Linux 都支持，在 KiwiVM 的 Install new OS 里选。系统随时可以重装，重装会清空数据，操作前记得备份。

**Q：搬瓦工 KVM 和 CN2 GIA-E 架构是一样的吗？**

A：都是 KVM 架构，区别在线路。KVM 基础套餐走普通线路（如 DC8 ZNET），CN2 GIA-E 套餐走中国电信 CN2 GIA 优化线路，国内访问速度有明显差距，晚高峰下差距更大。

**Q：BBR 必须手动开吗？**

A：不一定。选带 `bbr` 后缀的系统镜像，或者 Ubuntu 22.04 / Debian 12，装完基本就是开的，sysctl 确认一下就行。

**Q：买了之后 IP 被墙怎么办？**

A：KiwiVM 有免费换 IP 功能（需要符合条件），CN2 GIA-E 套餐也可以迁机房顺带换 IP。搬瓦工的 CN2 GIA 线路相对稳定，被墙频率比普通线路低一些，这也是价格差在那里的原因之一。

**Q：搬瓦工支持退款吗？**

A：支持 30 天退款保证，不满意全额退。我有朋友用了快一个月觉得速度达不到预期，提了工单最后退回来了，正常走流程没有问题。

---

如果你就是想找一台稳定的 VPS 做代理、建站或者跑点服务，搬瓦工架构教程里最关键的事其实就一件：选对套餐，然后把 BBR 开起来。剩下的都是照着步骤来，很难出大问题。

预算有限就先入 KVM 基础版，性价比够的就直接上 CN2 GIA-E，两者架构一样，用法完全相同。

👉 [前往搬瓦工选择最适合你的套餐方案](https://bit.ly/BandWagonhost)
