# Cloudflare SaaS 回源 CNAME 优选域名 — 中国可达实测清单

实测时间：2026-11-28 12:20–12:56 (Asia/Shanghai)，本机直连（不走 10808 代理）
判定方法：
1. 阿里 DNS 223.5.5.5 + DNSPod 119.29.29.29 双解析，确认 A 记录存在（排除投毒/单点）
2. TCP 443 三次握手计时（1.2–2 s 超时）
3. SNI 伪装测试：以 `www.cloudflare.com` 作 SNI 握手，返回证书 `CN=www.cloudflare.com / issuer=WE1` → 证明该 IP 是**真 Cloudflare 边缘节点**，而不是套壳反代/普通 VPS
4. 该项不通过 = 该域名不能作为 SaaS 优选 CNAME 目标（流量不会落到 CF 边缘）

## A 档：CF 边缘确认 + 延迟低（推荐，非原清单新增）

| 域名 | 实测最优 IP | TCP443 | 备注 |
|---|---|---|---|
| icook.hk | 104.21.90.210 / 172.67.161.104 | 117–125 ms | 官网站点用 CF，信誉好 |
| nrtcfdns.zone.id | 172.64.53.221 | 125 ms | 后缀 zone.id，泛域名池 |
| cloudflare-ip.mofashi.ltd | 172.66.212.14 | 156 ms | 5 个 A 记录 |
| cdn.tzpro.xyz | 172.67.173.17 / 104.21.80.17 | 123–134 ms | 双 IP，稳定 |
| cloudflare.182682.xyz | 172.66.134.136 | 118–133 ms | ⚠ 自家 SNI 握手失败（HandshakeFailure），做 CNAME 目标前先小流量验证 |

## B 档：CF 边缘确认，200–270 ms（可用、做备用）

| 域名 | 实测最优 IP | TCP443 | 备注 |
|---|---|---|---|
| cdn.2020111.xyz | 104.20.49.36 | 196–225 ms | 单 IP |
| cdns.doon.eu.org | 172.64.146.211 | 219–226 ms | eu.org 免费域 |
| fn.130519.xyz | 104.18.94.29 | 212–245 ms | 130519 系列子域 |
| bestcf.030101.xyz | 104.17.185.207 | 222 ms | Mingyu 维护，移动向 |
| cnae.top | 172.64.40.94 | 216–235 ms | 文档站 docs.cnae.top |
| time.is | 104.26.13.54 | 209–219 ms | 官方站，信誉极高 |
| staticdelivery.nexusmods.com | 104.18.42.54 | 228–242 ms | NexusMods 静态分发 |

## 原清单复核（11 条全部解析正常，实测结论如下）

| 域名 | 状态 | TCP443 最优 | 备注 |
|---|---|---|---|
| saas.sin.fan | ✔ CF 边缘 | 119–134 ms | 仅 1 个 A，偶发 443 挂起，建议配 ≥2 备用 |
| cdn.9889888.xyz | ✔ CF 边缘 | 124–255 ms | 5 个 A，波动大，出现过 HTTP 521 |
| cf.877774.xyz | ✔ CF 边缘 | 214–229 ms | 26 个 A，泛域名 `aaa.`/`123.` 均有效，池大 |
| cf.0sm.com | ✔ CF 边缘 | 188–233 ms | 2–3 个 A，手动更新 |
| cf.090227.xyz | ✔ CF 边缘 | 216–233 ms | 43 个 A，CM 维护，带泛域名 |
| aaa.cf.090227.xyz | ✔ 同池 | 228–240 ms | 与 cf.090227.xyz 同一 IP 池 |
| 123.cf.090227.xyz | ✔ 同池 | 216–218 ms | 同上 |
| dns.5712360.xyz | ✔ CF 边缘 | 250–268 ms | 21 个 A，DNS 解析 492 ms（慢），线路质量一般 |
| ehvip.93at.com | ✔ CF 边缘 | 192–240 ms | 104.29.125.102/106，双 IP |
| cfip.1323123.xyz | ✔ CF 边缘 | 191–224 ms | 3 个 A |
| mfa.gov.ua | ✔ CF 边缘 | 191–231 ms | 乌克兰外交部，域名信誉高但按 SNI 归属他人站点，谨慎用于生产 |

## 已失效 / 不可用（别再引用）

| 域名 | 原因 |
|---|---|
| cf.877771.xyz | 自家 SNI 返回 HandshakeFailure，不可作 CNAME 目标 |
| cfd.url0.top | 同上，握手被 reset |
| cf.130519.xyz | 连接被重置 |
| cf.008500.xyz | TCP 通但 TLS 断开 |
| cf.345673.xyz | TCP 443 直接失败 |
| nrt.xxxxxxxx.nyc.mn | TCP 443 失败 |
| 777.ai7777777.xyz | 64.190.63.222，SNI alert 112，非 CF 边缘 |
| cfip.cfcdn.vip | 34.41.139.193（GCP），非 CF 边缘，只是优选 IP 分发 |
| bestcf.top | 8.218.208.240（阿里云），非 CF 边缘 |
| www.visa.cn | 111.7.87.210（京东云），国内解析不走 CF |
| tencentapp.cn | 76.223.67.189（AWS Global Accelerator），非 CF |
| byoip.top | 216.198.79.1，AS209242 ByOIP 节点，仅响应自家 SNI，延迟 85–103 ms 但不能当通用 CNAME |
| download.yunzhongzhuan.com / cfyx.tencentapp.cn / cf.tencentapp.cn / cloudflare-dl.byoip.top / cf.900501.xyz / freeyx.cloudflare88.eu.org / cname.xirancdn.us / f3058171cad.002404.xyz / 8.889288.xyz / 115155.xyz / cf.zhetengsha.eu.org / cf.zerone-cdn.pp.ua / cfip.xxxxxxxx.tk / saas.sin.fun | NXDOMAIN（已删解析） |
| cf.515188.xyz / cloudflare.9jy.cc / xn--b6gac.eu.org | 有域名但无 A 记录 |

## 配置要点

1. 解析类型 **CNAME**，**必须关闭小黄云（仅 DNS）**，否则 CF 会重写解析，优选失效。
2. DNS 分线路：国内（电信/联通/移动）→ 优选 CNAME；默认/境外 → CF 回源域名，兼顾速度与安全。
3. 回源域名走「CF for SaaS → 自定义主机名」，免费额度 100 个主机名；SSL 模式设为 **灵活**，避免源站证书报错。
4. 每个业务域名配 **2–3 个优选目标**并定期复测（IP 池会被运营商干扰或限速，单域名失效是常态）。
5. 泛域名（`*.cf.090227.xyz`）可自定义前缀，避免热门前缀被针对性干扰。
6. ByoIP 类目标（AS209242 段）可能强制跳转到维护者站点，上线前务必用真实 Host 头验证返回内容是否被劫持。
