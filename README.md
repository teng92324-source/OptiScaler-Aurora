<div align="center">

# OptiScaler 极光版（个人维护构建 v1.1.3）

**简体中文单层面板 · RTX 40 多帧生成 · DLSS 神经渲染 · 维护与安全修复**

[![Aurora v1.1.3](https://img.shields.io/badge/Aurora-v1.1.3_(维护构建)-7c3aed?style=flat-square)](https://github.com/teng92324-source/OptiScaler-Aurora/releases/tag/aurora-v1.1.3)
![DLSS 310.9.1](https://img.shields.io/badge/DLSS-310.9.1-76b900?style=flat-square)
![Streamline 2.14.1](https://img.shields.io/badge/Streamline-2.14.1-2563eb?style=flat-square)

**[下载 v1.1.3](https://github.com/teng92324-source/OptiScaler-Aurora/releases/tag/aurora-v1.1.3) · [上游原仓库](https://github.com/abc354402600/OptiScaler-Aurora) · [安装与使用](https://github.com/abc354402600/OptiScaler-Aurora/blob/aurora/docs/GUIDE.zh-CN.md) · [游戏兼容性](https://github.com/abc354402600/OptiScaler-Aurora/blob/aurora/docs/COMPATIBILITY.zh-CN.md)**

</div>

> **说明**：本仓库是 [abc354402600/OptiScaler-Aurora](https://github.com/abc354402600/OptiScaler-Aurora) 的个人维护 Fork（非原作者、非 OptiScaler 或 NVIDIA 官方发行版），用于在原版停更后合入已验证的小范围 bug 修复与脚本安全加固。完整源代码、许可证及致谢均保留原样。

## v1.1.3 个人维护更新（基于 `bde8bcdc`）

- **保留原版核心体验**：继续使用熟悉的**简体中文单层面板**、`AdaMfgUnlock` + `AdaBlackwellKernels`（RTX 40 多帧生成路线）、DLSS SR/RR/FG `310.9.1`、Streamline `2.14.1` 及可选 DLSS 神经渲染 `310.8.0.0`。
- **包含上游已通过 CI 但未发版的 D3D12 修复**（`3b810809`）：将 `isUpscalerActive` 改为 `thread_local`，并修正 compute/graphics 两处 early UAV 跟踪条件。
- **移植显存警告兼容修复**（参考上游 `optiscaler/OptiScaler` `9a86df4d`）：在 `DLSSG_Dx12` 中不再将 `sl::Result::eWarnOutOfVRAM` 视为致命错误或触发帧保护暂停插帧，仅记录一次警告（适合 8 GB 显存显卡）。
- **安装、运行库同步与卸载脚本加固**：
  - `runtime_sync.ps1`：仅在文件复制与 SHA256 校验通过后才写入 manifest；备份文件采用哈希前缀命名避免覆盖旧备份；显式拦截锁定/不可读文件，防止 `Restore-All` 误判跳过并删备份；恢复后复核 SHA256；manifest 原子写入；修复 SL1 已恢复分支漏 `return` 的重复警告。
  - `setup_windows.bat`：生成的 `Remove_OptiScaler.bat` 补全清理 `nvngx.dll_dlssnr.dll`（及 `.exp/.lib/.pdb`）并支持交互选择是否保留 `OptiScaler.ini`；修正 PowerShell 修改配置时的 UTF-8 编码与正则锚定；为 OptiPatcher 下载增加 10 秒超时。
  - `setup_linux.sh`：`remove_optiscaler.sh` 补全清理 `OptiScaler/`、`nvngx.dll_dlssnr.*`、`runtime_sync.ps1`、`Check_DLSS_Runtime.bat`，新增 `--keep-config` 参数。

**性能提示**：本版以稳定性与脚本安全修复为主，相比 `v1.1.2` **没有大幅 FPS 提升**；如果你当前 `v1.1.2` 运行稳定，不强制升级。

**鸣潮等游戏排查提示**：日常游玩建议将 `OptiScaler.ini` 中 `[Log]` 设为 `LogToFile = false`（避免高频同步写日志造成卡顿）；`InterpolationCount` 从 0 开始计生成帧（`1 = 2X`、`2 = 3X`、`3 = 4X`）；不要在受反作弊保护的联网环境中使用或试图绕过反作弊。

---
## 主要功能

| 功能 | 说明 |
|---|---|
| RTX 40 多帧生成 | 在已验证的游戏配置中支持最高 **6X**，使用 NVIDIA DLSSG／MFG 路线；具体支持取决于游戏、显卡与运行库。 |
| DLSS 神经渲染 | 支持模型分辨率等参数调节，用于权衡画质与处理开销；属于实验性功能。 |
| 超分辨率与画质调节 | 继承 OptiScaler 的 DLSS、XeSS、FSR 后端及锐化、预设、输出缩放等功能；不同图形 API 的支持范围不同。 |
| 运行库同步 | 安装后检查兼容的 DLSS／Streamline 文件，备份、同步并校验；保留较新版本、原生 SL1 和无法安全识别的组。 |
| 游戏内面板 | 按 `Insert` 调节参数并保存配置。 |
| 恢复与排错 | 提供运行库检查和卸载恢复流程，便于处理游戏更新后的文件变化。 |

## v1.1.2 维护更新

> 主分支另有待发布修正：D3D12 跟踪开关按线程隔离、修正两处 UAV 跟踪条件，已通过 Windows 构建和专项检查。原 `v1.1.2` 下载包不包含这两项修正；本仓库 `v1.1.3` 已包含；大型状态跟踪重构仍未启用。

吸收官方 XeLL 模块选择修复，移除普通加载路径的全导出重定向；Vulkan 菜单不再提供不支持的 FFX／Combo 和强制 XeLL 选项。运行库与原有功能保持不变。

## v1.1.1 维护更新

修复零宽高交换链误判，补充 Control Resonant 帧生成兼容策略与可配置的 Streamline 自动下载控制。保留 v1.1 的运行库和功能；详情见[维护版发行说明](https://github.com/abc354402600/OptiScaler-Aurora/releases/tag/aurora-v1.1.2)。

## v1.1 功能基础

- **更新运行库**：DLSS SR／RR／FG 310.9.1、Streamline 2.14.1 及配套文件；可选 Neural Rendering 保持 310.8 Runtime／2.13 插件。
- **避免运行库降级**：不再用包内较旧版本覆盖游戏较新的运行库，继续保护原生 Streamline 1.x。
- **加强初始化与关闭处理**：修正部分失败被当作成功、清理责任丢失、句柄创建与重复释放等问题。
- **增加资源访问保护**：完善帧状态、Reflex、HUD／深度复制和设备归属检查，改善共享对象的 CPU 并发处理。
- **保留默认兼容策略**：`DualFeature=false`；不包含已停止开发的 RC3 自动多入口安装器。

本版已通过完整 Windows 编译、配置的兼容性专项检查、运行库清单与压缩包校验。[完整发行说明](https://github.com/abc354402600/OptiScaler-Aurora/releases/tag/aurora-v1.1.2)记录了改动和未解决限制。

## 快速开始

1. 从上方发行页下载 `.7z` 包，退出游戏，把**全部文件**解压到实际游戏 `.exe` 所在目录。可在游戏运行时通过任务管理器的“打开文件所在的位置”确认目录，然后退出游戏再安装。
2. 运行 `setup_windows.bat`，按提示选择加载入口。一般可从 `dxgi.dll` 开始，**异环使用 `winmm.dll`**；不要在同一目录同时部署多个 Aurora Proxy。
3. 检查安装和运行库同步结果，正常启动游戏，按 `Insert` 打开面板。首次先确认基础功能正常，再逐项调整帧生成和神经渲染设置。

安装提示完成不等于运行库同步一定成功；若出现同步警告，请先查看报告。详细步骤、更新与卸载见[使用指南](https://github.com/abc354402600/OptiScaler-Aurora/blob/aurora/docs/GUIDE.zh-CN.md)。

## 游戏兼容性

**“存在正常运行反馈”不等于“所有版本、显卡和切换场景均已验证”。**

| 游戏 | 已有记录与当前边界 |
|---|---|
| 巫师3 | 用户反馈 RTX 4080 Laptop、DLSSG 310.9.1、6X 正常运行；读图、动态 MFG 切换与轻微闪烁仍未完成全面回归。旧版 SL1 按实际文件保护，不把所有游戏版本固定判为 SL1。 |
| 异环 | 曾确认面板可打开及 6X 可运行，推荐 `winmm.dll`；角色、抽卡菜单卡顿另有社区缓解办法，未确认所有菜单均恢复多帧生成。 |
| 鬼武者：剑之道、黎明行者之血 | 保留此前 6X／神经渲染的兼容性记录，不视为 v1.1 全场景重新验证。 |
| 绝区零 | 组件异常 `11008`、闪退和文件消失反馈尚未确认解决。 |
| 原神、崩铁 | 不同桥接、运行库和游戏版本存在差异，没有覆盖全部环境的稳定性保证。 |

[查看兼容性细节与已知问题](https://github.com/abc354402600/OptiScaler-Aurora/blob/aurora/docs/COMPATIBILITY.zh-CN.md)。Aurora 不提供反作弊绕过；受反作弊保护的游戏可能拒绝加载，不应将上述记录理解为使用许可或安全保证。

## 文档与反馈

- [文档导航](https://github.com/abc354402600/OptiScaler-Aurora/blob/aurora/docs/README.md)：使用指南、兼容性、版本说明与开发资料。
- [更新记录](https://github.com/abc354402600/OptiScaler-Aurora/blob/aurora/Changelog.md) · [英文参数说明](https://github.com/abc354402600/OptiScaler-Aurora/blob/aurora/Config.md)。
- [提交问题](https://github.com/abc354402600/OptiScaler-Aurora/issues)：请附 Aurora 版本、游戏版本、显卡／驱动、Proxy 名称、FG 输入／输出、复现步骤及相关日志。

## 开源与致谢

感谢 [OptiScaler](https://github.com/optiscaler/OptiScaler)、原作者、社区 fork 和相关组件贡献者。上游原文与完整致谢保存在[上游说明存档](https://github.com/abc354402600/OptiScaler-Aurora/blob/aurora/README.upstream.md)，旧 fork 安装文档另作历史存档，不作为本版安装教程。

项目使用 [GPL-3.0](https://github.com/abc354402600/OptiScaler-Aurora/blob/aurora/LICENSE)；各随附组件依照各自许可证，参见 [Licenses](https://github.com/abc354402600/OptiScaler-Aurora/tree/aurora/Licenses)。
