# Caleb-SW | SolidWorks mechanical design skill

Caleb-SW is an agent skill for designing, modifying and reviewing SolidWorks parts and assemblies in Caleb's working style. It focuses on interfaces, load paths, assembly and disassembly, motion clearance and manufacturability.

Caleb-SW 是面向 SolidWorks 机械零件与装配体的技能，适合外骨骼、机器人、关节、支架和穿戴机构。先看原设计与改动范围，再根据用途、受力、装配和运动选择结构。

## v1.1.1

去锐和去毛刺使用后置倒角特征，保留有明确用途的功能圆角。按图纸、工艺和局部余量确定倒角值。保存前核对倒角截面和草图尺寸位置。

## v1.1.0

从原点或装配基准组织草图，用构造线、关键驱动尺寸、对称与阵列说明设计意图。成形后单独建立圆角和倒角，方便改值、压缩与复用。试版允许保留部分自由度。

可以说“沉淀本次设计经验到 Caleb-SW”，将纠错和验证经验分类写入本地技能。参见 [原生建模](caleb-sw/references/native.md) 和 [关节走线](caleb-sw/references/cable-routing.md)。

## Install in Codex / 安装

Download this repository with Code > Download ZIP and extract it. Copy the entire caleb-sw folder (including SKILL.md, agents and references) to `~/.agents/skills/caleb-sw` on macOS/Linux or `%USERPROFILE%\.agents\skills\caleb-sw` on Windows. For a project-only skill, copy it to the project's `.agents/skills/caleb-sw` instead.

解压后请保留整个 caleb-sw 文件夹，不要只复制 SKILL.md。Codex 通常会自动发现技能；若未显示，重启 Codex。其他支持 Agent Skills 的客户端请按其文档安装，不能保证所有 AI 自动发现或调用。

## When to use / 使用示例

Select caleb-sw in the skill picker or ask Codex to use $caleb-sw. For example: “Use caleb-sw to review this SolidWorks assembly: check the bracket connection, load path, fasteners and motion clearance. Preserve the existing parts unless a change is needed.”

例子：“使用 caleb-sw 接着我的装配修改这个支架，检查连接、标件、受力和运动避让。”请提供 SolidWorks 版本、现有文件、目标和必须保留的部分。单纯渲染、论文检索或 ANSYS 求解不默认触发本技能；实际文件操作取决于客户端和可用工具。

## Files / 文件

[SKILL.md](caleb-sw/SKILL.md) contains the skill instructions and trigger description. [agents/openai.yaml](caleb-sw/agents/openai.yaml) supplies interface metadata. [references](caleb-sw/references/) contains examples and native-file guidance. The repository can be edited and extended as the workflow evolves.

Codex skill locations and updates: https://learn.chatgpt.com/docs/build-skills
