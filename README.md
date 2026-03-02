# Coffee leaf pests and diseases

项目：咖啡叶病虫害图像分类与部署

## 简介
这是一个用于识别咖啡叶不同病害（Cerscospora、Leaf rust、Phoma）与健康叶片的图像分类项目，包含训练、验证、模型检查点与简单的 Web 部署脚本。

## 项目结构（主要文件）
- `dataset/`：数据集，包含 `train/`, `val/`, `test/` 三个子文件夹，每个子文件夹下按类别分文件夹。
- `train_Mo.py`：训练 MobileNetV3 的脚本。
- `train_VGG19.py`：训练 VGG19 的脚本。
- `val_Mo.py`、`val_VGG19.py`：验证脚本。
- `MobileNetV3.py`、`VGG19_model.py`：模型定义文件。
- `checkpoints/`：训练保存的模型权重（例如 `mobilenetv3_best.pth`、`vgg19_best.pth`）。
- `results/`：训练/验证结果与报告。
- `MOD_WebappDeploy.py`：简单预测/部署脚本，配合 `templates/Predict.html` 使用。
- `gpu_check.py`：检查 GPU 可用性的脚本。
- `requirements.txt`：依赖清单。

## 快速开始

1. 安装依赖：

```
pip install -r requirements.txt
```

2. 检查 GPU（可选）：

```
python gpu_check.py
```

3. 训练示例（根据需要选择模型）：

```
python train_Mo.py
python train_VGG19.py
```

4. 验证/评估：

```
python val_Mo.py
python val_VGG19.py
```

5. 使用训练好的模型进行预测/部署（示例）：

```
python MOD_WebappDeploy.py
```

模型权重默认位于 `checkpoints/`，结果与报告保存在 `results/` 下相应子文件夹中。

## 数据准备
请确保 `dataset/` 下的 `train/`, `val/`, `test/` 目录按类别组织（每类一个子文件夹），示例结构已包含在仓库中。

## 可配置项
- 如果脚本内有超参数或路径，请在对应脚本顶部查看并修改默认设置（例如学习率、batch size、输入尺寸等）。

## 常见问题
- 如果内存或显存不足，尝试减小 `batch size` 或使用更小的输入尺寸。
- 如果找不到 GPU，请运行 `gpu_check.py` 并检查 CUDA / 驱动是否正确安装。

## 结果与可视化
训练过程生成的日志、分类报告与训练历史保存在 `results/` 中，可以用来绘制学习曲线或生成混淆矩阵。

## 贡献与联系
如需我调整 README 内容、添加具体运行示例参数或完整的超参数说明，请告诉我您想要的细节或示例命令。
