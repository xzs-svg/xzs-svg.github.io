---
title: MYCTF-WP
date: 2026-12-13 15:58:58
tags:
  - CTF
categories:
  - CTF
---
# WEB
## dragonball
按F12
![](https://xzs-svg.github.io/images/1.png)
神殿运维备忘（上线前清理）
    · 一星球咒文前段：shen
    · 二星球咒文后段已改走响应头下发，不再写在本文件
    · 咒语 = 前段 + 后段，首尾相接，共 8 个字符
然后找到响应头
![](https://xzs-svg.github.io/images/2.png)
得到后面四个字节：ron7
咒语为：shenron7，输入咒语后进入到第一殿。
![](https://xzs-svg.github.io/images/3.png)
地址改为：http://80-16ba3fc2-600e-4c55-ad7c-ce58c05e22f0.challenge.ctfplus.cn/temple/01.php?star=1
进入到第二殿

需要进行POST传参，随便传啥都行

然后进入第三殿

和第二殿一样的操作

然后进入到第四殿

根据描述，需要将User-Agent的值改成mingyue

最后一步

想要进入第五殿需要添加Referer，值为第四殿的地址

还要将地址改为第五殿的地址

最后得到flag为MYCTF{dr4g0n_b4ll_h77p_m4st3r}