- # V2Ray一键安装脚本
  
支持 V2Ray 绝大多数传输协议，WebSocket + TLS，HTTP/2，Shadowsocks，动态端口，集成 BBR 和锐速优化等。
  
  ## 前言
  
  V2Ray 官网：[https://www.v2ray.com](https://www.v2ray.com/)
  
  V2Ray 是一个于 Shadowsocks 之后非常好用的代理软件，但是由于 V2Ray 的配置略复杂，GUI 客户端不完善，所以 V2Ray 并没有像 Shadowsocks 在科学上网人群之中那么流行。
  不过我想，像我这种小小白萌新，更需要的是一个好用的一键安装脚本……
  所以，此脚本是为了方便像我这种小小白萌新更加容易去使用 V2Ray，配置 V2Ray。希望对你有帮助 ^_^
  
  > 如果你是毫无经验的小白，搭建 V2Ray 请看此教程：[V2Ray搭建详细图文教程](https://github.com/xyz690/v2ray/wiki/V2Ray搭建详细图文教程)
  
  ## 这是一个提示
  
  真是无聊，折腾啥啊。如果你担心 IP 被墙，建议买个 [搬瓦工 Just My Socks ](https://justmysocks.xyz/buy-justmysocks/)先凑合用着就可以了，**被墙自动换 IP，无须担心 IP 被墙！**Just My Socks 是搬瓦工出品的代理服务，质量可靠，优质 CN2 GIA 线路，并且支持退款，放心无忧。
  
  想要搭建 V2Ray，就必须要拥有一台 VPS。
  
  我们**推荐使用**：[搬瓦工（Bandwagon Host）](https://bwh88.net/aff.php?aff=64104) VPS 来搭建 V2Ray，搬瓦工是一个对中国用户极度友好的 VPS 商家，有香港，CN2 GIA 等线路，支持支付宝付款，当然也是支持退款的！
  
  **搬瓦工注册教程：**[搬瓦工注册教程](https://www.itblogcn.com/article/bwg-register.html)
  
  **查看搬瓦工全部在售套餐：**[搬瓦工在售CN2 GIA-E、CN2、KVM、中国香港CN2 GIA套餐实时在售列表](https://www.itblogcn.com/bwg/index.html)
  
  ## 温馨提示
  
  1. xinyTTP/2 除外)
  
  2. 支持 屏蔽广告
  
  3. 支持 配置 Shadowsocks
  
  4. 支持 下载客户端配置文件 (不用 Xshell 也可以下载)
  
  5. 客户端配置文件同时支持 SOCKS 和 HTTP
  
  6. 支持 生成 V2Ray 配置二维码链接 (仅适用部分客户端)
  
  7. 支持 生成 V2Ray 配置信息链接
  
  8. 支持 生成 Shadowsocks 配置二维码链接
  
  9. 支持修改 V2Ray 传输协议
  
  10. 支持修改 V2Ray 端口
  
  11. 支持修改 动态端口
  
  12. 支持修改 用户ID
  
  13. 支持修改 TLS 域名
  
  14. 支持修改 Shadowsocks 端口
  
  15. 支持修改 Shadowsocks 密码
  
  16. 支持修改 Shadowsocks 加密协议
  
  17. 自动启用 BBR 优化 (如果内核支持)
  
  18. 集成可选安装 BBR (by teddysun.com)
  
  19. 集成可选安装 锐速 (by moeclub.org)
  
  20. 一键 查看运行状态 / 查看配置信息 / 启动 / 停止 / 重启 / 更新 / 卸载 / 等等…
  
  21. 人性化向导 & 纯净安装 & 卸载彻底
  
      
  
  哈哈哈..我故意要写够 23 条的。说着当然，脚本肯定都会有如上所说的功能。
  
  

## 安装 V2Ray

> 温馨提醒，此脚本默认屏蔽一些不友好的网站！(仅限轮子相关)

要求：Ubuntu 16+ / Debian 8+ / CentOS 7+ 系统
推荐使用 Debian 9 系统，脚本会自动启用 BBR 优化。
备注：不推荐使用 Debian 8 系统，因为 Caddy 申请证书可能会出现一些莫名其妙的问题

输入下面命令回车，你可以复制过去，然后在 Xshell 界面按 Shift + Insert 即可粘贴，不能按 Ctrl + V 的。。

```
bash <(curl -s -L https://git.io/v2ray.sh)
```

> 如果提示 curl: command not found ，那是因为你的 VPS 没装 Curl
> ubuntu/debian 系统安装 Curl 方法: `apt-get update -y && apt-get install curl -y`
> centos 系统安装 Curl 方法: `yum update -y && yum install curl -y`
> 安装好 curl 之后就能安装脚本了

然后选择安装，即是输入 1 回车
选择传输协议，如果没有特别的需求，使用默认的 TCP 传输协议即可，直接回车
选择端口，如果没有特别的需求，使用默认的端口即可，直接回车
是否屏蔽广告，除非你真的需要，一般来说，直接回车即可

![安装 V2Ray](https://raw.githubusercontent.com/xyz690/cloudimg/main/data/68747470733a2f2f692e6c6f6c692e6e65742f323031392f30312f30352f356333303532323463666530352e6a7067.jpg)

是否配置 Shadowsocks ，如果不需要就直接回车，否则就输入 Y 回车
Shadowsocks 端口，密码，加密方式这些东西自己看情况配置即可，我个人当然是全部直接回车。。
OK，按回车继续

![配置 Shadowsocks](https://raw.githubusercontent.com/xyz690/cloudimg/main/data/68747470733a2f2f692e6c6f6c692e6e65742f323031392f30312f30352f356333303532323461643131632e6a7067.jpg)

安装信息，如果确保没有什么问题了，按回车继续

![安装信息](https://raw.githubusercontent.com/xyz690/cloudimg/main/data/68747470733a2f2f692e6c6f6c692e6e65742f323031392f30312f30352f356333303532323438636133652e6a7067.jpg)

(备注，安装信息会因你的配置而变化..不用在乎这截图)
(备注，由于我懒…脚本显示的一些信息可能会跟上面的截图有少许不同，但实际上都是很简单明了的)

## V2Ray 安装完成

OK，此时 V2Ray 已经安装完成了。

![V2Ray 安装完成](https://raw.githubusercontent.com/xyz690/cloudimg/main/data/68747470733a2f2f692e6c6f6c692e6e65742f323031392f30312f30352f356333303532323462626437352e6a7067.jpg)

如上图所示，V2Ray 配置信息，Shadowsocks 配置信息都有了
如果你使用过 Shadowsocks ，那么现在你可以测试一下 Shadowsocks 配置了，看看是否能正常使用。
如果你使用过 V2Ray 某些客户端，那么现在也可以测试一下配置了。
(备注，可能某些 V2Ray 客户端的选项或描述略有不同，但事实上，上面的 V2Ray 配置信息已经足够详细，由于客户端的不同，请对号入座。)

## V2Ray 客户端使用教程

暂停一下，我想，看这篇的孩子多数都是萌新，由于 V2Ray 已经安装完成了，所以此时你应该尝试使用 V2Ray 来连接上真正的互联网了。

**各平台的v2ray客户端地址：**

(✪ω✪)

### Windows v2ray客户端：

**下载方式一：网盘(直接解压可用)**

【v2ray-windows-64.exe】：[https://cloud.degoo.com/share/uJWFAUsuO3fbBe](https://cloud.degoo.com/share/uJWFAUsuO3fbBe)

解压【【【点击v2rayN.exe启动】】】

**下载方式二：GitHub**

客户端：下载[v2rayN.zip](https://github.com/2dust/v2rayN/releases/download/3.19/v2rayN.zip)

【[v2rayN-v2rayN.exe-Github Release](https://github.com/2dust/v2rayN/releases)】 [https://github.com/2dust/v2rayN/releases](https://github.com/2dust/v2rayN/releases)

内核：下载`v2ray-windows-64.zip`文件，注意版本和上面服务端版本要一致！！！

【[v2ray-windows-64.zip Github Release](https://github.com/v2ray/v2ray-core/releases/tag/v4.25.0)】 [https://github.com/v2ray/v2ray-core/releases/tag/v4.25.0](https://github.com/v2ray/v2ray-core/releases/tag/v4.25.0)

对`v2ray-windows-64.zip` 和 v2rayN 进行解压，然后将 v2rayN 目录下所有文件复制到`v2ray-windows-64`解压后的目录，即两个下载好的文件需要在同一目录。

【【【点击**v2rayN.exe**启动】】】

注意电脑右下角 <font color='cornflowerblue'>V</font> 图标，双击图标，点右上角 **服务器** ，添加[VMess]服务器。

(*^▽^*)(*^▽^*)(*^▽^*)(*^▽^*)(*^▽^*)(*^▽^*)

**进行配置:**

客户端的配置需要根据你的服务端进行相应的配置，因为你的服务端协议可能是vmess等。

如果你的服务端配置是协议vmess，则配置如下：（**这里传输协议把tcp改为kcp，伪装协议改为kcp**）



![15.png](https://raw.githubusercontent.com/xyz690/cloudimg/main/data/img_5ea112995ff23.png)

保存后，右键电脑右下角 <font color='cornflowerblue'>V</font> 图标

![img](https://raw.githubusercontent.com/xyz690/cloudimg/main/data/img_5ea112837dc1f.png)

**(✪ω✪)**

### Android v2ray客户端：

**下载方式一：网盘(APK直接安装)**

【APK】：[https://cloud.degoo.com/share/8WRnSeIyS3uJnK](https://cloud.degoo.com/share/8WRnSeIyS3uJnK)

**下载方式二：GitHub**
需要你去网上找设备相应的CPU架构并进行选择下载：
[https://github.com/2dust/v2rayNG/releases](https://github.com/2dust/v2rayNG/releases)

**使用方法:**

```javascript
(1）打开 v2rayNG APP
(2）点击右上角 + 号
(3）选择 手动输入[Vmess]
(4）别名随意，地址(填服务器外网IP地址)，端口(你设置的V2Ray端口)，用户ID，额外ID:0，加密方式:auto，其他设置默认
(5）右上角 √ 保存
(6）右下角 V图标 点击启动.
(7）打开浏览器试试吧
```

**(✪ω✪)**

### MacOS v2ray客户端:

[https://github.com/Cenmrev/V2RayX/releases](https://github.com/Cenmrev/V2RayX/releases)

**(✪ω✪)**

### Linux内核 v2ray客户端：

Debian、Ubantu、CentOS等电脑桌面发行版（不能完全通用，可以尝试一下）
[https://github.com/jiangxufeng/v2rayL/releases](https://github.com/jiangxufeng/v2rayL/releases)
**(✪ω✪)**

### IOS v2ray客户端：

需要国外账号，推荐shadow（小火箭）rocket，quantumult（圈），kitsunebi

## V2Ray 管理面板

现在可以尝试一下输入 `v2ray` 回车，即可管理 V2Ray

![V2Ray 管理面板](https://raw.githubusercontent.com/xyz690/cloudimg/main/data/68747470733a2f2f692e6c6f6c692e6e65742f323031392f30312f30352f356333303532323463363036652e6a7067.jpg)

## TCP 阻断

如果你觉得你的小鸡出现了这种情况，那么可以尝试使用 UDP 协议相关的 mKCP
当然，用了我的脚本那是很简单的啦，直接输入 `v2ray config` 然后选择修改 V2Ray 传输协议
之后再选择 mKCP 相关的就行咯
备注：使用 mKCP 或许还可以提高速度，但由于 UDP 的原因也许会被运营商 Qos，这是无解的。

## 快速管理 V2Ray

`v2ray info` 查看 V2Ray 配置信息
`v2ray config` 修改 V2Ray 配置
`v2ray link` 生成 V2Ray 配置文件链接
`v2ray infolink` 生成 V2Ray 配置信息链接
`v2ray qr` 生成 V2Ray 配置二维码链接
`v2ray ss` 修改 Shadowsocks 配置
`v2ray ssinfo` 查看 Shadowsocks 配置信息
`v2ray ssqr` 生成 Shadowsocks 配置二维码链接
`v2ray status` 查看 V2Ray 运行状态
`v2ray start` 启动 V2Ray
`v2ray stop` 停止 V2Ray
`v2ray restart` 重启 V2Ray
`v2ray log` 查看 V2Ray 运行日志
`v2ray update` 更新 V2Ray
`v2ray update.sh` 更新 V2Ray 管理脚本
`v2ray uninstall` 卸载 V2Ray

## 优化 V2Ray

由于本人的脚本在 Debian9 系统会自动开启 BBR 优化加速了，所以不需要再安装 BBR 优化了，
如果你还是觉得网络比较慢的话，你可以尝试使用含有 mKCP 的传输协议，这个 mKCP 的东东，简单一点说就像 Kcptun 一样加速，并且还能进行伪装 (可选)，但是由于 mKCP 是使用 UDP 协议的，也许运营商会限速得更加厉害，网络变得更加慢。但不管怎么样，你都可以随时尝试一下。
服务器输入 `v2ray config` 回车，然后选择 修改 V2Ray 传输协议，再接着选择 mKCP 相关的传输协议即可
如果你是使用其他商家的 VPS 并且是按照此教程流程来安装 V2Ray 的话，那么你可以输入 `v2ray bbr` 回车，然后选择安装 BBR 或者 锐速 来优化 V2Ray
只是还想再啰嗦一下，如果你是使用国际大厂的 VPS，并且是按照此教程流程来安装 V2Ray 的话，请自行在安全组 (防火墙) 开放端口和 UDP 协议 (如果你要使用含有 mKCP 的传输协议)

## WebSocket + TLS

实现 WebSocket + TLS 超级无敌简单，前提是要拥有一个能正常解析的域名 (并且知道怎么解析域名)
服务器输入 `v2ray config` 回车，然后选择 修改 V2Ray 传输协议，再选择 WebSocket + TLS，即是输入 4，接着输入你的域名，然后我都懒得说了，脚本都那么简单明了，我还瞎BB干嘛…
哈哈…可能有不少人在折腾 V2Ray 实现 WS + TLS 的时候真的是搞到很蛋痛咯，有些人的教程可能说得不是很清楚，或者是直接忽略小白萌新这些亲爱的用户，嗯，小白们好好加油吧，请尽量多学一些基础知识，别总是做伸手党，对于毫无交集的陌生人，人家并没有任何义务要帮你的啊
偷偷跟你说…使用 WebSocket + TLS 会有断流的问题
多说一句，不要被某些人带节奏，WS + TLS 并不是 V2Ray 的神级配置，该墙还是会墙，墙你不需要理由
备注一下啦，这里我没写怎么教你注册域名啦，怎么解析域名啦，如果你真的想要使用 WebSocket + TLS，那就 自己谷歌摸索一下，其实好简单的啦！
我本人并没有在使用 WS + TLS (WebSocket + TLS)，我用 TCP，就是用一键脚本全程回车的那种懒人

## HTTP/2

实现 HTTP/2 (h2) 也超级无敌简单，和 WebSocket + TLS 一样，也就是只要一个域名就够
服务器输入 `v2ray config` 回车，然后选择 修改 V2Ray 传输协议，再选择 HTTP/2，即是输入 16，然后………看上面的 WebSocket + TLS 的相关。
备注一下，HTTP/2 相比 WS + TLS (WebSocket + TLS) ，在浏览网页时有一些优势。速度是差不多的啦

## mKCP

mKCP 这个东东其实就是 KCP 协议，反正你知道是能提速的就行，但是不保证都能提速，还能避免 TCP 阻断，但是也可以会被运营商 Qos.
使用方法：服务器输入 `v2ray config` 回车，然后选择 修改 V2Ray 传输协议，之后再选择 mKCP 相关的就行

## 搬瓦工 VPS 速度慢

由于本教程使用了 搬瓦工 VPS 做为教程的一部分，那么相信有些新接触 VPS 的同学可能会是按照教程使用了 搬瓦工 VPS 。
如果你觉得搬瓦工 VPS 速度慢，你可以尝试修改一下端口，服务器输入 `v2ray config` ，，然后选择 修改 V2Ray 端口 即可，建议使用常见的端口，比如说 443，当然，为了更加安全隐蔽，你可以直接尝试使用 WebSocket + TLS 或者 HTTP/2 协议，但是使用这两个协议对于没有接触过 域名 的同学相对来说会是比较困难的。
搬瓦工 VPS 速度慢的一个主要原因可能会是因为端口限速，如果你已经修改端口为 443，速度还是慢的话，我建议你尝试使用 mKCP 协议。

## Telegram 专用代理

> 重要提醒：不建议使用 V2Ray 的 MTProto 代理！
> 推荐使用： https://github.com/cutelua/mtg-dist

~~如果你在使用 Telegram 的话，你可以配置一个 Telegram 的专用代理，这样来，在某些情况下你就不需要再开一个代理软件了。
输入 `v2ray tg` 即可配置 TG 专用代理
配置 Telegram MTProto~~

![配置Telegram MTProto](https://raw.githubusercontent.com/xyz690/cloudimg/main/data/68747470733a2f2f692e6c6f6c692e6e65742f323031392f30312f30352f356333303532323438656137342e6a7067.jpg)

~~Telegram MTProto 配置信息~~

![Telegram MTProto 配置信息](https://raw.githubusercontent.com/xyz690/cloudimg/main/data/68747470733a2f2f692e6c6f6c692e6e65742f323031392f30312f30352f356333303532323438613130662e6a7067.jpg)

## V2Ray 多用户

目前此 V2Ray 一键脚本只支持配置一个 V2Ray 账号…一个 Shadowsocks 账号
说着当然，如果你是大佬，配置 多用户 这种事，不是分分钟的事么？

## 查看配置 / 修改配置 / 端口 / 传输协议…… ？

请看上面的快速管理。。。或者直接输入 `v2ray` 回车，找到你想要执行的功能。

## 哪个传输协议好？

心中无杂念，用 TCP
ISP 常作怪，用 动态端口
小鸡速度不好，用 mKCP（易被墙）
处子之身，用 WS + TLS

## V2Ray 脚本说明

[V2Ray 一键安装脚本](https://github.com/xyz690/v2ray/wiki/V2Ray一键安装脚本)

## 反馈问题

请先查阅：[V2Ray 一键安装脚本疑问集合](https://233v2.com/post/10/)
Github 反馈：[ https://github.com/xyz690/v2ray/issues](https://github.com/xyz690/v2ray/issues)
任何有关于 V2Ray 的问题，请自行到 V2Ray 官方反馈。

## 资助 V2Ray

如果你觉得 V2Ray 很好用，能解决你的某些问题，请考虑 [资助 V2Ray 发展 ](https://www.v2ray.com/chapter_00/02_donate.html)。