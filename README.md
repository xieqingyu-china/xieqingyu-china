<p align="center">
  <img src="./assets/profile-hero-formal.svg" width="100%" alt="谢清宇 / NikeXie：把复杂系统做成可验证的产品">
</p>

<h1 align="center">谢清宇 · NikeXie</h1>

<p align="center">
  <strong>谢清宇工作室 / XIEQINGYU PROGRAM STUDIO</strong><br>
  产品工程 · 本地 AI · 系统适配 · 互动内容
</p>

<p align="center">
  <img alt="产品工程" src="https://img.shields.io/badge/产品工程-0E1116?style=for-the-badge">
  <img alt="本地 AI" src="https://img.shields.io/badge/本地_AI-2F6BFF?style=for-the-badge">
  <img alt="系统适配" src="https://img.shields.io/badge/系统适配-0E1116?style=for-the-badge">
  <img alt="互动内容" src="https://img.shields.io/badge/互动内容-2F6BFF?style=for-the-badge">
  <a href="https://github.com/xieqingyu-china"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-xieqingyu--china-0E1116?style=for-the-badge&logo=github"></a>
</p>

## 你好，我是谢清宇

我在做三件事：

1. 把想法做成能运行、能交付的产品；
2. 把复杂的系统与实验整理成别人可以复现的资料；
3. 把本地 AI 能力变成真正进入工作流的工具。

我喜欢从真实问题出发，先做出最小可运行版本，再用实测数据、清晰的文档和可恢复的设计把它变成长期能维护的成果。

> 先跑通，再深入；先留下证据，再展开叙事。

## 引用产品

<p align="center">
  <strong>把品牌需求、硬件边界和实际工作流接在同一条工程链路上</strong><br>
  工程协作 · 本地 AI · 系统适配 · 可复现交付
</p>

| 引用公司 | 引用产品 | 我负责的工作 | 当前状态 |
| --- | --- | --- | --- |
| **机械革命 MECHREVO** | 极光 X 2025 | OpenCore EFI、1401/NVIDIA 图形链路、功能矩阵、恢复入口与 SHA-256 校验 | 已发布 |
| **通义千问 / Qwen** | Qwen-Image 2.1 Turbo | 8 GB 显存本地化部署、智能体技能、分辨率与重绘强度实测、故障处理 | 已发布 |
| **HP ProBook** | 440 G8 × MX450 | 无 MUX 双显卡实测、OpenCore EFI、NullMoth 驱动边界、诊断与性能数据 | 已发布 |

<p align="center">
  <a href="https://github.com/xieqingyu-china/Mechrevo-Aurora-X-2025-EFI">
    <img src="./assets/partner-mechrevo.png" width="100%" alt="谢清宇工作室与机械革命合作图">
  </a>
</p>

<p align="center">
  <sub><strong>机械革命 × 谢清宇工作室</strong> · 让移动工作站真正进入 macOS 工作流</sub>
</p>

<p align="center">
  <a href="https://github.com/xieqingyu-china/image-2.1-turbo-agent-skill">
    <img src="./assets/partner-qwen-image-2-1.png" width="100%" alt="谢清宇工作室与千问图像 2.1 合作图">
  </a>
</p>

<p align="center">
  <sub><strong>Qwen-Image 2.1 × 谢清宇工作室</strong> · 把消费级显卡上的图像生成做成可交付能力</sub>
</p>

<p align="center">
  <a href="https://github.com/xieqingyu-china/HP-ProBook-440-G8-1401-MX450-EFI">
    <img src="./assets/partner-hp-probook-440-g8.png" width="100%" alt="谢清宇工作室与 HP ProBook 440 G8 的 1401 / NullMoth MX450 实机适配展示图">
  </a>
</p>

<p align="center">
  <sub><strong>HP ProBook 440 G8 × 谢清宇工作室</strong> · 把无 MUX 双显卡边界做成可复核的实机记录</sub>
</p>

> 以上项目以公开产品场景、联合视觉与已完成的技术协作为依据；社区适配不等于厂商认证，每项成果都给出代码、方法、数据边界或恢复路径。

## 公开项目

<p align="center">
  <img src="./assets/project-showcase-formal.svg" width="100%" alt="谢清宇工作室公开项目：极光 X 2025 OpenCore EFI、千问图像 2.1 Turbo 本地技能与 HP ProBook 440 G8 MX450 EFI">
</p>

### 01 · 机械革命极光 X 2025 OpenCore EFI

面向 **机械革命极光 X 2025** 的 macOS Sequoia 社区适配仓库，整理 OpenCore 配置、EFI、1401/NVIDIA 系统侧图形链路、恢复入口、功能矩阵和验证记录。

- 内置显示：2560 × 1600，180 Hz，HiDPI
- 已验证：启动、NVIDIA 图形路径、Wi-Fi、蓝牙、2.5 GbE、音频、键盘、电池、USB、摄像头
- 仍待解决：内置 I2C 触控板没有生成可用 HID 设备
- 全部公开配置已脱敏，并同时维护组件说明和 SHA-256 校验

[查看仓库](https://github.com/xieqingyu-china/Mechrevo-Aurora-X-2025-EFI) ·
[1401 驱动图谱](https://github.com/xieqingyu-china/Mechrevo-Aurora-X-2025-EFI#1401-%E5%9C%A8%E6%9C%AC%E9%A1%B9%E7%9B%AE%E4%B8%AD%E7%9A%84%E5%AE%9E%E9%99%85%E6%95%88%E6%9E%9C)

### 02 · 千问图像 2.1 Turbo 本地智能体技能

面向 **8 GB 显存消费级显卡** 的本地文生图、图生图与参考图编辑技能。仓库把重绘强度、分辨率边界、输出核验和故障处理写成可执行规范，并附带完整基准脚本与图表。

- 60 组分辨率 × 比例测试，57 组成功
- 最快生成 14.9 秒，冷启动 24.2 秒
- 全局显存峰值 7090 MB，GPU 温度最高采样 84.9°C
- 4K 输出明确区分“原生生成”和“后处理缩放”

[查看仓库](https://github.com/xieqingyu-china/image-2.1-turbo-agent-skill) ·
[实测汇总](https://github.com/xieqingyu-china/image-2.1-turbo-agent-skill/blob/main/benchmark-results/summary.md)

### 03 · HP ProBook 440 G8 MX450 OpenCore EFI

面向 **HP ProBook 440 G8、i5-1135G7、Iris Xe 与 MX450** 的 macOS 实机适配记录。仓库完整保留脱敏 EFI、系统扫描、硬件/性能原始报告、兼容性矩阵和 NullMoth 驱动状态。

- 已验证启动、内屏输出、NullMoth 四个 kext 加载与设备识别
- 当前边界：MX450 无显示头，Metal 不可用，HDMI 无画面
- `nmhybrid=1` 实验曾触发内核崩溃，已在稳定快照中移除
- 明确区分“驱动已加载”和“Metal 设备可用”，不把系统流畅度伪装成 GPU 跑分

[查看仓库](https://github.com/xieqingyu-china/HP-ProBook-440-G8-1401-MX450-EFI) ·
[实机报告](https://github.com/xieqingyu-china/HP-ProBook-440-G8-1401-MX450-EFI/blob/main/docs/TEST-REPORT.md)

## 工作室地图

<p align="center">
  <img src="./assets/studio-directions-formal.svg" width="100%" alt="谢清宇工作室的四个创作方向：产品工程、本地 AI、系统适配、互动内容">
</p>

| 方向 | 正在做的事 |
| --- | --- |
| 产品工程 | Boss Buddy / BossBuddy Pro、桌面客户端、CLI、网站与品牌工具链 |
| 本地 AI | 千问图像 2.1 Turbo、消费级显卡量化部署、智能体技能、可复现实测 |
| 系统适配 | Windows、macOS、OpenCore、1401、驱动链路、硬件识别与恢复设计 |
| 互动内容 | 造物岛、雾港航线、HTML 游戏、短视频、3D 打印与视觉叙事 |

部分项目仍在本地迭代，因此只呈现方向与已验证结果，不虚构仓库链接或完成度。

## 我的设计原则

| 原则 | 具体做法 |
| --- | --- |
| 从真实问题出发 | 不先堆技术名词，先确定设备、用户、约束和失败边界 |
| 先跑通再美化 | 先把主链路跑通，再整理交互、文档与视觉 |
| 用数据说话 | 图片、性能与兼容性结论同时说明环境、方法和数据边界 |
| 结果必须能维护 | 写清版本、来源、许可证、校验值和恢复路径 |
| 保留协作来源 | 明确记录人与 AI 助手共同讨论、实测和迭代形成的过程 |

## 技术栈

<p>
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=111111">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-5FA04E?style=flat-square&logo=nodedotjs&logoColor=white">
  <img alt="Rust" src="https://img.shields.io/badge/Rust-111111?style=flat-square&logo=rust&logoColor=white">
  <img alt="HTML" src="https://img.shields.io/badge/HTML-E34F26?style=flat-square&logo=html5&logoColor=white">
  <img alt="PowerShell" src="https://img.shields.io/badge/PowerShell-5391FE?style=flat-square&logo=powershell&logoColor=white">
</p>

<p>
  <img alt="Windows" src="https://img.shields.io/badge/Windows-0078D4?style=flat-square&logo=windows11&logoColor=white">
  <img alt="macOS" src="https://img.shields.io/badge/macOS-111111?style=flat-square&logo=apple&logoColor=white">
  <img alt="OpenCore" src="https://img.shields.io/badge/OpenCore-2F6BFF?style=flat-square">
  <img alt="NVIDIA" src="https://img.shields.io/badge/NVIDIA-76B900?style=flat-square&logo=nvidia&logoColor=white">
  <img alt="Qwen" src="https://img.shields.io/badge/Qwen_Image-2F6BFF?style=flat-square">
</p>

## 现在关注

- 让 1401 图形链路在极光 X 2025 上更稳定，并继续追踪触控板问题；
- 把本地图像模型压缩到真实可用的显存预算，同时保持结果可核验；
- 把产品原型、内容创作与 AI 工作流连接成可复用的系统；
- 让每一份公开成果都具备清楚的中文说明、数据来源和恢复路径。

## 关于这个主页

这里的项目大多从真实设备、真实工作台和真实内容任务开始。谢清宇与 AI 助手通过持续讨论、调试、实测和反复修订，把零散经验整理成产品、文档与工具。

本主页的原创文字与视觉采用 [MIT License](LICENSE)。各项目引用的模型、驱动、内核扩展和第三方素材继续遵循各自上游许可证。

---

<p align="center">
  <sub>谢清宇工作室 · 用工程把想法落到现实。</sub>
</p>
