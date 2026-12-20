<div align="center">
  <img src="assets/app-icon.png" alt="Material Agent Logo" width="96" height="96" />
  <h1>Material Agent</h1>
  <p><strong>面向独立开发者的 macOS 宣传物料创作与多平台发布桌面工作台</strong></p>
  <p>本地代码仓库解析 · Codex / Antigravity 并行生成视频与图文 · A/B 同屏审核对比 · 小红书 / 抖音自动发布</p>

  <p>
    <img src="https://img.shields.io/badge/macOS-11.0%2B%20Apple%20Silicon%20(arm64)-18181b?style=flat-square&logo=apple&logoColor=white" alt="macOS 11.0+ Apple Silicon" />
    <img src="https://img.shields.io/badge/Apple-Developer%20ID%20%E7%AD%BE%E5%90%8D%E4%B8%8E%E5%85%AC%E8%AF%81-16a34a?style=flat-square" alt="Apple Developer ID 签名与公证" />
    <img src="https://img.shields.io/badge/%E5%BA%94%E7%94%A8%E5%86%85%E6%9B%B4%E6%96%B0-%E9%98%BF%E9%87%8C%E4%BA%91%20OSS%20%E5%9B%BD%E5%86%85%E6%BA%90-f59e0b?style=flat-square" alt="阿里云 OSS 国内更新源" />
  </p>

  <p>
    <a href="#下载与安装"><strong>下载与安装</strong></a> ·
    <a href="#核心能力"><strong>核心能力</strong></a> ·
    <a href="#应用内自动更新"><strong>自动更新</strong></a> ·
    <a href="#使用前提"><strong>使用前提</strong></a> ·
    <a href="#问题反馈"><strong>问题反馈</strong></a>
  </p>
</div>

---

## 这是什么？

**Material Agent** 是为独立开发者和产品团队打造的 **macOS 本地桌面工作台**，打通 **「本地代码仓库 → AI 双引擎并行生成宣传物料 → 可视化审核对比与对话返工 → 多平台自动发布」** 的完整闭环。

本仓库用于公开发布 **Material Agent** 的正式安装包说明、版本更新日志与下载入口。

---

## 核心能力

- **多引擎、多模式并发创作且原仓库零污染**：支持单选或同时调度 `Codex` 与 `Antigravity`，按 **小红书（视频 / 图文 / 长文）** 与 **抖音（视频 / 图文 / 文章）** 独立派生任务会话与隔离工作区（位于 `~/MaterialAgent/workspaces/`），绝不修改原代码仓库。
- **全功能审核与 A/B 同屏对比**：内置产物清单校验与音视频流检查，支持同项目多任务同屏对比播放、视频任意帧截取设为封面、双平台标题/正文/`#话题` 在线编辑，以及续接原 AI 会话进行对话式局部返工与历史版本切换。
- **小红书 / 抖音多渠道自动发布**：依托 `ego lite`（`ego-browser`）自动检测平台登录态，未登录时一键唤起扫码接力；支持视频、图文、长文/文章自动填单与草稿/发布切换，具备防重复提交安全锁，遇页面改版或弹窗时自动触发 `Codex` 协助排障。
- **环境检测、后台防休眠与系统通知**：应用内集成配套工具环境检测与官方安装包引导，创作与发布运行期间自动防休眠保活，产出就绪、需要扫码或发布完成时发送 macOS 通知提醒。
- **Apple 公证签名 + 应用内热更新**：采用 Apple Developer ID 签名与公证，内置阿里云 OSS 国内高速更新源，新版本可在应用内直接下载并重启覆盖升级。

---

## 下载与安装

- **系统要求**：macOS 11.0 及以上，Apple Silicon（M 系列，`arm64`）
- **分发格式**：`.dmg` 安装镜像（应用内更新使用 `.zip` 热更包）
- **下载入口**：首版正式发布后，可前往 **[GitHub Releases 页面](https://github.com/yanquankun/material-agent-releases/releases)** 获取最新版本的更新日志与阿里云 OSS 国内高速 `.dmg` 下载链接。

### 首次安装步骤

1. 在 [Releases 页面](https://github.com/yanquankun/material-agent-releases/releases) 下载对应版本的 `Material Agent-<版本号>-arm64.dmg`。
2. 双击打开 `.dmg` 镜像，将 **Material Agent.app** 拖入 **「应用程序（Applications）」** 文件夹。
3. 从 **「应用程序」** 目录打开 **Material Agent**（请勿直接从只读 `.dmg` 镜像中启动，否则应用内自动更新无法覆盖安装）。
4. 首次与本机 `Codex`、`Antigravity` 等桌面端协同调度时，按 macOS 系统弹窗授予自动化（AppleEvents）等必要权限即可。

---

## 应用内自动更新

安装并移入 `/Applications` 后，后续升级无需重复手动下载 `.dmg`：

- **检查时机**：应用启动 5 秒后自动检查、切回窗口或系统唤醒时检查（60 秒冷却）、每小时定期检查；也可随时通过顶部菜单栏 **「Material Agent → 检查更新...」** 或应用内 **「设置 → 软件更新」** 手动检查。
- **下载方式**：默认在侧边栏轻提醒发现新版本，点开查看更新日志后由你点击下载（可在设置中切换为后台自动下载）；下载期间可取消或切换后台运行，也可跳过当前版本。
- **任务保护**：若当前有创作或发布任务正在运行，重启安装前会给出明确提醒，避免误中断进行中的任务。

---

## 使用前提

- **账号登录**：使用创作与发布工作台功能需登录堃堃通行证账号（软件检查更新通道不受登录状态限制）。
- **本机协同工具**：物料创作需配合本机已安装的 `Codex` 或 `Antigravity`，自动发布需配合 `ego lite` 浏览器；可在应用内「环境与工具」入口查看状态并按引导安装。

---

## 问题反馈

如遇到安装、更新或使用问题，欢迎在 [Issues](https://github.com/yanquankun/material-agent-releases/issues) 提交反馈，并附上 macOS 版本、当前应用版本号与复现步骤。
