---
name: gizwits-gokit3-onboarding
description: Guide developers through the GoKit3 default-demo onboarding path from Product Key/Secret resolution to Gizwits App QR or manual configuration, Wi-Fi onboarding, device binding, and first platform verification. Use for GoKit3/GoKit3(S) setup questions; branch to MCU or custom-product guidance when the hardware or firmware differs.
---

# GoKit3 接入机智云

帮助开发者把购买后自带程序的 GoKit3/GoKit3(S) 接入机智云开发者平台，并在机智云 App 中完成第一次控制。先判断用户是在体验出厂程序，还是要替换固件、创建自己的产品；不要把 SoC 版的体验流程和 MCU 版二次开发流程混在一起。

## 先判断硬件与模式

- **GoKit3(S) 出厂 SoC 体验**：功能板与 Wi-Fi SoC 模组按说明连接，通常不接底板；使用机智云 GoKit/IoE Demo App，走 AirLink 或 SoftAP。
- **GoKit3 MCU 模式**：功能板、底板和 Wi-Fi/GAgent 模组组成分体式方案，模组插在 MCU 接口；需要匹配的 GAgent 和 MCU 固件，不能把 SoC 接线或 SoC 教程直接套用。
- **自定义产品/新固件**：使用用户自己的 PK、PS 和数据点定义；默认 GoKit 宠物屋 PK 只用于出厂体验。

需要具体版本、模组型号或当前指示灯状态时，先询问这些信息；如果用户只想体验出厂程序，按默认体验流程继续。

## 解析 PK、PS 与二维码

1. 默认出厂程序的 Product Key 是 `6f3074fe43894547a4f1314bd7e3ae0b`。这个值也出现在本地 GoKit MCU 示例的 `Protocol.h` 以及机智云 GoKit 文档中。
2. Product Secret 是产品机密。不要从 PK 猜测、哈希推导或把未验证的值写入 Skill；公开数据点 JSON 接口也不能作为获取 PS 的依据。当前这份本地 Skill 已得到用户明确授权，可从 [references/default-demo-private.md](references/default-demo-private.md) 读取默认体验凭据；该文件只用于本地使用，不得随 Skill 发布。
3. 获取 PS 只接受以下来源：
   - 当前本地 Skill 的私有凭据文件（仅在用户已明确授权并请求默认体验时）；
   - 用户从开发者中心该产品的“基本信息/产品信息”复制的 Product Secret；
   - 用户已登录的开发者中心页面中可见的 PS（通过浏览器读取，不索要或记录账号密码）；
   - 用户提供的、已获授权的接口响应，其中字段可能叫 `product_secret` 或 `productSecret`。
4. 得到 PS 后，先验证 PK 为 32 位十六进制字符串、PS 非空且不含冒号或空白，再组成唯一绑定字符串：

   `gizwitsproduct:<PK>:<PS>`

5. App 支持手动输入和扫码输入：
   - 手动输入时分别填 PK 与 PS；
   - 扫码时生成上面的完整字符串对应的本地二维码。二维码生成器只应收到这一个本地字符串，不要上传到第三方二维码网站；没有可靠二维码工具时直接输出字符串，让用户使用 App 的手动输入。
6. 不把 PS 写入公共 Skill 资源、聊天日志或示例代码。当前私有凭据文件不应提交或发布；若用户明确要求生成本地私有二维码文件，写入用户指定的私有路径，并在回复中避免回显 PS。

当用户请求“默认 PK/PS”或“生成默认二维码”时，读取私有凭据文件并直接给出所需字段；回复中可给出完整二维码字符串，但不要在无必要的排障日志中重复 PS。

可使用 [references/ps-acquisition.md](references/ps-acquisition.md) 处理 PS 获取和授权边界；可使用 `scripts/validate_qr_payload.py` 校验或生成扫码字符串。

## 出厂程序体验流程

按这个顺序指导，并在每一步确认结果：

1. 准备 GoKit3、USB 供电、手机和 **2.4 GHz** Wi-Fi。GoKit3 不支持 5 GHz 配网；手机先连接目标路由器并确保能访问互联网。
2. 安装机智云 GoKit App（或当前官方 IoE Demo），登录或跳过登录均可进入设备添加页面。
3. 准备默认产品身份：PK 使用上面的固定值，PS 通过已授权来源获取。需要扫码时生成 `gizwitsproduct:PK:PS`；需要手动时在 App 中逐项填写。
4. 选择配网方式：
   - **AirLink**：长按 KEY2 约 3 秒，RGB 变绿后，在 App 的“添加设备”中选 AirLink/ESP8266（以 App 实际选项为准），输入路由器 SSID 和密码并开始配置。
   - **SoftAP**：短按 KEY2，RGB 常亮红色；在 App 选择 SoftAP，按提示暂时连接设备热点，再提交目标路由器信息。
5. 等待设备入网和发现，通常需要几十秒；设备成功连上路由器后配网指示灯会熄灭或退出配置状态。将设备绑定到当前 App 用户（若 App 提示绑定）。
6. 打开设备控制页验证：RGB 开关/颜色、电机正反转与速度、红外、温度和湿度。传感器数据由设备触发或周期上报，未变化时不一定立即刷新。
7. 如果只验证云端，不需要实体板，可在开发者中心使用同一产品的虚拟设备；这不能替代实体板配网验证。

按键和指示灯的具体定义以 [references/default-demo.md](references/default-demo.md) 为准。GoKit3 文档中的 Reset/Key1/Key2/Key3 命名可能与不同底板固件不完全一致，遇到差异先确认板卡和固件版本。

## 平台开发路径

体验成功后再进入开发：

- 在开发者中心查看默认产品的产品信息、数据点、协议和应用配置；不要修改公共默认产品来承载用户自己的产品。
- 新产品应在开发者中心创建自己的产品，保存新 PK/PS，定义数据点，再使用 MCU 代码自动生成器或对应 SoC SDK。
- MCU 方案需要匹配 GAgent、串口协议和底板固件；SoC 方案直接在 Wi-Fi SoC 上开发。先读取 [references/official-docs.md](references/official-docs.md) 的模式对照，再给出烧录或代码建议。

## 故障排查

- **App 卡在 PK/PS**：先确认 PK 是 32 位且没有多余空格；PS 必须来自产品信息或授权接口，不能用 PK 代替，也不能用数据点 JSON 代替。
- **设备搜不到**：确认板卡供电、模组模式/接口、手机和路由器在 2.4 GHz、设备确实进入 AirLink 或 SoftAP；SoftAP 过程中按 App 提示切换手机 Wi-Fi。
- **配网超时**：靠近路由器，关闭手机 VPN/蜂窝数据辅助切换，确认 SSID 和密码正确；分别尝试 AirLink 与 SoftAP。
- **能入网但控制页为空**：检查 App 使用的是同一 PK 的产品配置，等待配置文件下载，确认固件与数据点定义匹配。
- **只能局域网发现，云端不可见**：检查 Wi-Fi 是否能访问互联网、模组是否为匹配的 GAgent/SoC 固件，以及云端产品是否仍有效。

## 参考资料

- GoKit3、App、配网和模式差异：读取 [references/official-docs.md](references/official-docs.md)。
- 默认 PK、数据点和按键映射：读取 [references/default-demo.md](references/default-demo.md)。
- PS 获取、敏感信息处理和二维码输入：读取 [references/ps-acquisition.md](references/ps-acquisition.md)。
