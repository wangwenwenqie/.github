# 望闻问切 · WangWenWenQie

**开源、零隐私落库 (Zero-PHI) 的医学影像量化分析与临床 AI 报告核查工具集**  
*Open-source, local-first, Zero-PHI medical imaging quantification and clinical AI-report verification tools.*

---

## 核心理念 / Principles

- **Zero-PHI 本地运行 / Local-First Privacy**: 所有 DICOM 解析、配准、量化与阅片均在本地完成；公开仓库仅包含数学算法、脱敏工作流与合成体模测试，绝不提交任何患者影像或个人健康信息。
- **可审计与物理一致性 / Physical Fidelity & Auditability**: 从 `HFS/IOP` 坐标系校验、`SpacingBetweenSlices` 与 PACS `IM` 映射，到物理尺度 3D Hessian 与积分质量比，每一步均明确量化盲区与置信度。
- **非诊断辅助边界 / Non-Diagnostic Boundary**: 定量工具用于辅助影像复核与快速定位，**不构成医疗诊断或临床决策依据**。

---

## 开源项目 / Repositories

- **[`lung-scan`](https://github.com/wangwenwenqie/lung-scan)** — 本地多期肺部 CT 结构化分析与纵向随访工作站（支持 **N=1** 单期出报告、**N=2** 双期对比、**N≥3** 多期纵向轨迹跟踪，内置同步多视口 PACS `IM` 阅片器、物理空间 3D Hessian 检出、未腐蚀胸膜下壳层及局部 NCC 原片锁定）。

---

> [!IMPORTANT]
> **免责声明 / Medical Disclaimer**  
> 本组织下属全部代码与报告输出均为量化影像工程研究与辅助核对工具，**不能替代执业放射科医师及临床主治医师的直接阅片与医学诊断**。请携带完整原始 DICOM 在医院 PACS 上由专科医师复核确认。
