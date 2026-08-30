# StormCrew-Screensaver-Windows 🌩️

**English** | [中文](#中文)

> The classic **Storm Crew** macOS dynamic screensavers, ported to Windows as a single `.scr` file. All 4 videos are embedded — no installer, no runtime, works out of the box on Windows 10/11.

---

## 中文

把 macOS 的 **Storm Crew** 动态屏保(Storm #1 / #1 Dark / Storm #2 / #2 Dark)移植到了 Windows。整个仓库就是一个成品 **`Storm.scr`**(约 33MB),4 支视频已全部内嵌:

- ✅ **零依赖**:基于 Windows 自带的 .NET Framework 运行,Win 10 / 11 开箱即用,无需安装任何东西
- ✅ **深浅色主题**:自动跟随系统深浅色模式切换亮色/暗色版视频(也可手动固定),还原 macOS 原版体验
- ✅ **双款式可选**:Storm #1 / Storm #2 随意组合
- ✅ **多显示器**:每个屏幕独立全屏播放,视频铺满裁切(与 macOS 观感一致)
- ✅ **无缝循环**:基于媒体时间线循环,切换无黑屏闪动
- ✅ **完整屏保协议**:支持设置页内嵌小窗预览(`/p`)和带实时预览的配置对话框(`/c`)

## 📦 安装

1. 下载本仓库的 [`Storm.scr`](./Storm.scr)
2. 如果文件是从浏览器下载的,先右键 → **属性** → 勾选 **解除锁定** → 确定
3. 如图，右键再点击“安装”
<img width="575" height="777" alt="image" src="https://github.com/user-attachments/assets/d5c3945a-9e7b-45bc-88d5-b20e30c24be3" />
4. 如图2
<img width="1125" height="667" alt="image" src="https://github.com/user-attachments/assets/3a102741-ccee-4567-9250-3f30689a7066" />
5. 应用设置即可
<img width="595" height="682" alt="image" src="https://github.com/user-attachments/assets/24091f9f-97dc-4595-9848-5410474450c6" />

## 🖥️ 使用

1. 打开 **设置 → 个性化 → 锁屏界面 → 屏幕保护程序设置**
2. 屏幕保护程序下拉框选择 **Storm**
3. 点 **预览** 试播,点 **设置** 调整选项,设定等待时间后确定

> 💡 想立刻试玩:直接双击 `Storm.scr` 即可全屏播放,动一下鼠标退出。

## ⚙️ 配置

| 选项 | 说明 |
| --- | --- |
| 深浅色主题 — **自动** | 默认。浅色系统播亮色版(白底),深色系统播暗色版(黑底) |
| 深浅色主题 — **浅色 / 深色** | 手动固定播放亮色版或暗色版 |
| 屏保款式 — **Storm #1 / Storm #2** | 选择款式 |
| 静音播放 | 默认开启 |
| 运行期间保持屏幕常亮 | 默认开启,防止显示器在屏保播放时休眠 |

主题 × 款式 共对应 4 支视频(Storm #1、#1 Dark、#2、#2 Dark),设置对话框内置实时预览。配置保存在注册表 `HKCU\Software\StormScreensaver`。

## ❓ 常见问题

<details>
<summary><b>双击/安装时弹出 SmartScreen 或杀毒软件警告?</b></summary>

`.scr` 本质是可执行文件,且本屏保未做代码签名,SmartScreen 可能提示"已保护你的电脑"(点"仍要运行"即可),个别杀软也会误报。介意图标的话可以不安装,仅复制到 System32 使用。**请务必只从本仓库官方 Release 下载。**
</details>

<details>
<summary><b>下拉列表里找不到 Storm?</b></summary>

说明 `.scr` 不在 `C:\Windows\System32` 里。用"右键 → 安装"或手动复制进去后重开设置窗口。
</details>

<details>
<summary><b>打开是黑屏不播放?</b></summary>

需要系统能解码 H.264。Windows 10/11 自带;欧洲 **N 版**系统需在"设置 → 应用 → 可选功能"中安装**媒体功能包**。
</details>

<details>
<summary><b>怎么退出?鼠标动了就退正常吗?</b></summary>

正常。任意按键、点击、或鼠标移动超过 10px 都会退出(轻微抖动不会误退)。
</details>

<details>
<summary><b>视频文件存放在哪?会占用 C 盘吗?</b></summary>

首次运行时内嵌视频自动释放到 `%LOCALAPPDATA%\StormScreensaver\`(共约 33MB)——因为"右键→安装"只会把 .scr 单独复制进 System32。删除该文件夹即可回收空间,下次运行会自动重新释放。
</details>

## 🧹 卸载

1. 删除 `C:\Windows\System32\Storm.scr`
2. 删除文件夹 `%LOCALAPPDATA%\StormScreensaver`
3. (可选)删除注册表项 `HKCU\Software\StormScreensaver`

## ⚠️ 免责声明

- 本仓库仅提供 macOS `.saver` 屏保到 Windows 格式的**转换产物**,便于个人在 Windows 上继续使用已获取的 Storm Crew 屏保内容
- **Storm Crew 名称、标识与视频内容的版权归其原作者/版权方所有**。请确认你已合法获得相应内容,勿用于商业用途;如有侵权请联系删除
- 屏保程序按"现状"提供,不附带任何明示或默示的担保

---

<div align="center">

如果喜欢,点个 ⭐ 再走～

</div>
