# SenseNova U1.6 全流程工作流 · ComfyUI

**在下鱼酥** 制作的社区工作流。在同一张画布中切换文生图和多图编辑，两种模式共用模型、画幅和 8 步 Turbo 开关，各自可以开启原生自修正。

**[下载工作流 JSON](https://github.com/yusu-02/ComfyUI-SenseNova-U1.6-All-in-One/raw/refs/heads/main/%E5%95%86%E6%B1%A4%E5%85%A8%E6%B5%81%E7%A8%8B%E5%B7%A5%E4%BD%9C%E6%B5%81.json)** · [查看节点配置](./商汤全流程工作流.json) · [模型文件](https://huggingface.co/Comfy-Org/SenseNova-U1/tree/main)

## 准备环境

使用支持 SenseNova U1.6 和原生循环节点的 [ComfyUI](https://github.com/Comfy-Org/ComfyUI)。通过 ComfyUI Manager 安装 [rgthree-comfy](https://github.com/rgthree/rgthree-comfy) 和 [ComfyUI-KJNodes](https://github.com/kijai/ComfyUI-KJNodes)，分别用于模式切换和编辑前后拼图。安装后重启 ComfyUI。

将下面两个文件放到对应目录。建议同时准备 LoRA，即使关闭 Turbo，部分环境仍会检查模型文件名。

| 文件 | 相对于 ComfyUI 的目录 |
| --- | --- |
| [sensenova_u1.6_8b_mot_bf16.safetensors](https://huggingface.co/Comfy-Org/SenseNova-U1/resolve/main/checkpoints/sensenova_u1.6_8b_mot_bf16.safetensors) | `models/checkpoints/` |
| [sensenova_u1.6_8b_mot_8step_lora_bf16.safetensors](https://huggingface.co/Comfy-Org/SenseNova-U1/resolve/main/loras/sensenova_u1.6_8b_mot_8step_lora_bf16.safetensors) | `models/loras/` |

## 第一次出图

1. 将下载的 JSON 拖入 ComfyUI。保持模型加载、共享尺寸和总控面板开启。
2. 在红色总控选择 **MODE_01 文生图**，在节点 `#20` 填入提示词。可直接试用文件内的《第十三秒》海报示例。
3. 第一次试跑可将 `#95` 调到 1 MP，关闭 `#98` 自修正，先验证单次采样。生成结果默认保存在 `output/SenseNova-U1.6/`，文件名以 `T2I` 开头。

## 参数速查

| 控件 | 原文件设置 | 调整方式 |
| --- | --- | --- |
| Turbo · `#3` | 关闭，35 步，CFG 3.5 | 开启后使用 8 步 LoRA，CFG 1 |
| 共享画幅 · `#95` | 16∶9，4 MP，32 像素对齐 | 按显存和构图调整总像素与比例 |
| 自修正 · `#98` / `#99` | 文生图与编辑均开启 | 关闭对应开关可切回单次采样 |
| 循环 · `#103` / `#120` | 最多 5 次，包含首轮 | 模型可提前结束，每轮不一定都出图 |

## 图像编辑

切换至 **MODE_02 图像编辑**，重新上传自己的图片。原文件已连接图 1 和图 2，默认指令是将图 1 改成图 2 的画风。仅使用一张时，断开 `#47` 到 `#64` 的图 2 连线，再把 `#62` 改为单图编辑指令。需要更多参考图时，将图 3–5 的 IMAGE 输出依次接入 `#64` 的空端口。

`#89` 默认开启，使用共享画幅。关闭后跟随图 1 处理后的尺寸。编辑结果默认保存在 `output/SenseNova-U1.6/`，文件名以 `Edit` 开头。对比图由 `#138` 单独保存，文件名前缀为 `ComfyUI`。

> **兼容性提示**　此处提供原始导出文件，尚未在原生 ComfyUI 完成端到端出图测试。如果编辑对比图节点 `#137` 无法从 `#88` 取得图像，可把 `#134` 的输出直接接到 `#137` 的 `image_2`，保留 `#134` 到 `#88` 的保存连线。

[商汤模型说明](https://huggingface.co/sensenova/SenseNova-U1.6-8B-MoT) · [ComfyUI 官方模板](https://github.com/Comfy-Org/workflow_templates)
