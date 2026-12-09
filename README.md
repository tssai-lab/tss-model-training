# TSS 模型训练平台

![模型训练、模型发布与推理三个阶段](docs/images/training-banner.svg)

从一次推理结果，追溯到对应的模型、训练数据和代码版本。

[![使用指南](docs/images/badges/guide.svg)](docs/guide.md)
[![React 前端源码](docs/images/badges/frontend.svg)](https://github.com/tssai-lab/tss-model-training/tree/frontend-dev)
[![Spring Boot 后端源码](docs/images/badges/backend.svg)](https://github.com/tssai-lab/tss-model-training/tree/backend/backend)
[![正式交付版 v2026.09.14](docs/images/badges/release.svg)](https://github.com/tssai-lab/tss-model-training/releases/tag/v2026.09.14)

![训练模型发布页面显示发布状态、模型版本和“使用此模型推理”入口](docs/images/model-publication.png)

*训练完成后，已发布的模型可以直接用于推理；版本历史保留本次训练使用的数据和代码。*

## 核心能力

- **训练管理**　选择基础模型、数据集和代码版本，跟踪训练进度、日志与指标。
- **模型发布**　按训练方案校验产物，发布新模型版本并记录来源。
- **推理追溯**　查看预测结果，定位推理所用的模型及其来源训练任务。
