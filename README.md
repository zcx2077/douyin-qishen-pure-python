# 抖音七神纯算（x-gorgon / x-argus / x-helios / x-medusa）

> 抖音 Android 41.6.0 七神请求头纯 Python 还原：围绕 `libmetasec_ml.so` 对齐 `x-gorgon`（8404）、`x-helios`、`x-medusa` 等签名头；不依赖真机、frida 或 unidbg 运行时。

**关键词 / Keywords**：`抖音七神` · `Douyin Qishen` · `x-gorgon` · `x-gorgon 8404` · `x-argus` · `x-ladon` · `x-khronos` · `x-helios` · `x-medusa` · `x-perseus` · `x-ss-stub` · `libmetasec_ml.so` · `pure Python`

## 如果你正在遇到这些问题

- `x-gorgon` 算出来和真机样本对不上，或换了版本就失效
- 带 `x-common-params-v2` 时签名 query 对不上
- body 改成 zstd / gzip 后 `x-ss-stub` 算错
- 40.8 升到 41.6 后 seed、头长度或字段结构变了
- `x-helios` / `x-medusa` 只能重放抓包，不会现算
- 不知道 passport 接口该带哪些头、哪些头带了反而被拒

## 做了什么

- 围绕 `libmetasec_ml.so` 还原 Android 41.6.0 的七神请求头，纯 Python 生成：
  `x-khronos`、`x-gorgon`（8404）、`x-ss-stub`、`x-ss-req-ticket`、`x-argus`、`x-helios`、`x-medusa`、`x-ladon`、`x-perseus`。
- 逐项与真机样本对齐：
  - `x-gorgon` 8404：**26/26** 真机样本整串复现
  - `x-helios`：**22/22** 逐字节复现
  - `x-medusa`：端到端 wire **78/78** 逐字节复现（头部 + 载荷）
  - `x-ss-stub`：按解压后的 body 原文计算
  - 带 `x-common-params-v2` 时，签名串按 `q + cp` 拼接
- 处理 40.8 → 41.6 的 build 差异：seed 中段、body 编码、`x-perseus` 长度、`x-medusa` 长度变化等。
- 做过消融实验区分：哪些头必须现算、哪些头在特定接口上不能带、哪些头可以沿用快照。
- 实靶测试：纯算签名请求 feed 接口拿到正常 `aweme_list` 数据；篡改签名则被拦成空壳。

## 已知边界

- 给定 proto 后 `x-medusa` 可以端到端纯算；proto 中个别 hash 字段的公式仍在补，自动构造 proto 时会用模板 / 随机占位并保持 wire 自洽。
- `x-ladon` / `x-perseus` 目前按形状 / 随机生成，部分场景服务端不校验值，仍待进一步确认。
- 接口行为会区分「连接被掐断」「83 字节空壳」「业务错误 json」等失败形态，排查时要先分清是哪一层。
- 这里只记录思路与指标，不公开核心实现代码、密钥、常量和可直接复用的成品。

## 相关专题

- [Imperva reese84 纯算](https://github.com/zcx2077/reese84-pure-python)
- [Akamai Bot Manager 纯算](https://github.com/zcx2077/akamai-bot-manager-pure-python)
- [GeeTest 纯协议与识别](https://github.com/zcx2077/geetest-captcha-pure-protocol)
- [网易易盾验证码纯协议与识别](https://github.com/zcx2077/yidun-captcha-pure-protocol)
- [京东拼图滑块 PC / M 端](https://github.com/zcx2077/jd-slider-pc-mobile)
- [hCaptcha 协议还原与 hsw 补环境（Steam / Stripe）](https://github.com/zcx2077/hcaptcha-protocol)
- [腾讯验证码纯协议与点选识别](https://github.com/zcx2077/tencent-captcha-pure-protocol)
- [抖音滑块 App / Web](https://github.com/zcx2077/douyin-slider-app-web)
- [TikTok 滑块 App / Web](https://github.com/zcx2077/tiktok-slider-app-web)
- [航空航司爬虫](https://github.com/zcx2077/airline-flight-data-crawler)
- [回到主页](https://github.com/zcx2077/zcx2077)

## 技术交流

- QQ：**262076739**（备注 GitHub）
- Telegram：[bibilabu4399](https://t.me/bibilabu4399)
- 可以聊：七神各头的作用与取舍、gorgon 8404、helios / medusa wire 对齐、版本升级差异
- 不公开：核心实现代码、密钥、常量、可直接复用的成品

> 仅用于自有业务或获得授权的安全测试；不提供针对未授权目标的攻击工具。

---

## English

> Pure Python reproduction of Douyin Android 41.6.0 "Qishen" request signing headers around `libmetasec_ml.so`: `x-gorgon` (8404), `x-helios`, `x-medusa`, and more — no device, frida, or unidbg runtime required.

**Keywords**: `Douyin Qishen` · `x-gorgon` · `x-gorgon 8404` · `x-argus` · `x-ladon` · `x-khronos` · `x-helios` · `x-medusa` · `x-perseus` · `x-ss-stub` · `libmetasec_ml.so` · `pure Python`

### Problems this work addresses

- `x-gorgon` does not match real-device captures, or breaks after an app update
- Signing query mismatches when `x-common-params-v2` is present
- `x-ss-stub` is wrong after body encoding switches to zstd / gzip
- Seed, header lengths, or field structure change from 40.8 to 41.6
- `x-helios` / `x-medusa` can only be replayed from captures, not generated live
- Unclear which headers should be sent on passport endpoints and which ones cause rejection

### What I did

- Reverse-engineered Douyin Android 41.6.0 Qishen headers around `libmetasec_ml.so` and generate them in pure Python:
  `x-khronos`, `x-gorgon` (8404), `x-ss-stub`, `x-ss-req-ticket`, `x-argus`, `x-helios`, `x-medusa`, `x-ladon`, `x-perseus`.
- Verified header by header against real-device captures:
  - `x-gorgon` 8404: **26/26** full-string matches
  - `x-helios`: **22/22** byte-for-byte matches
  - `x-medusa`: end-to-end wire **78/78** byte-for-byte matches (header + payload)
  - `x-ss-stub`: computed from the decompressed body plaintext
  - When `x-common-params-v2` is present, the signed string uses `q + cp`
- Handled 40.8 → 41.6 build differences: seed middle segment, body encoding, `x-perseus` length, `x-medusa` length, etc.
- Ran ablations to separate headers that must be computed on the fly, headers that should be omitted on certain endpoints, and headers that can reuse a captured snapshot.
- Live test: a pure-Python signed request to the feed endpoint returned real `aweme_list` data; tampering with the signature got rejected with an empty shell.

### Known limits

- Given a proto, `x-medusa` can be generated end-to-end in pure Python; formulas for a few hash fields inside proto are still being completed, so auto-built protos use template / random placeholders while keeping the wire self-consistent.
- `x-ladon` / `x-perseus` are currently shape-compatible / random; some endpoints do not validate their values, pending further confirmation.
- Endpoint behavior distinguishes "connection reset", "83-byte empty shell", and "business error JSON"; identify the layer first when debugging.
- Only approach and metrics are documented here; core implementation code, keys, constants, and ready-to-use end products are not published.

### Related topics

- [Imperva reese84 pure Python](https://github.com/zcx2077/reese84-pure-python)
- [Akamai Bot Manager pure Python](https://github.com/zcx2077/akamai-bot-manager-pure-python)
- [GeeTest pure protocol & recognition](https://github.com/zcx2077/geetest-captcha-pure-protocol)
- [NetEase Yidun CAPTCHA pure protocol & recognition](https://github.com/zcx2077/yidun-captcha-pure-protocol)
- [JD puzzle slider PC / M-site](https://github.com/zcx2077/jd-slider-pc-mobile)
- [hCaptcha protocol & hsw environment patching (Steam / Stripe)](https://github.com/zcx2077/hcaptcha-protocol)
- [Tencent CAPTCHA pure protocol & click recognition](https://github.com/zcx2077/tencent-captcha-pure-protocol)
- [Douyin slider App / Web](https://github.com/zcx2077/douyin-slider-app-web)
- [TikTok slider App / Web](https://github.com/zcx2077/tiktok-slider-app-web)
- [Airline flight data crawler](https://github.com/zcx2077/airline-flight-data-crawler)
- [Back to profile](https://github.com/zcx2077/zcx2077)

### Technical exchange

- QQ: **262076739** (just mention GitHub)
- Telegram: [bibilabu4399](https://t.me/bibilabu4399)
- Happy to discuss: Qishen header roles and selection, gorgon 8404, helios / medusa wire alignment, version upgrade differences
- Not shared: core implementation code, keys, constants, or ready-to-use end products

> For own business or authorized security testing only; no attack tools for unauthorized targets.
