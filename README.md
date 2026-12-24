# SSD-DEIM: Preserving Multi-Scale Fidelity and Geometric Priors for Dense Camouflaged Small Object Detection

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)
[![PyTorch 2.0+](https://img.shields.io/badge/PyTorch-2.0+-EE4C2C.svg)](https://pytorch.org/)

<sub>Official PyTorch implementation of *SSD-DEIM: Preserving Multi-Scale Fidelity and Geometric Priors for Dense Camouflaged Small Object Detection*</sub>

> **Author:** Aaditya Nahar Jain

---

## Overview

Detecting green fruit in unmanaged orchards is unusually hard. The fruit is nearly the same color as the leaves, targets are small, and they grow in tight clusters. We call this the **SSD setting**: **S**mall targets, high **S**pectral similarity, and **D**ense spatial distribution.

SSD-DEIM is an end-to-end detector built on [DEIM](https://arxiv.org/abs/2411.14426) (CVPR 2025). It keeps DEIM's dense one-to-one matching and adds three modules that target the failure modes of dense camouflaged detection:

| Module | Full name | Failure mode it addresses |
|--------|-----------|---------------------------|
| **DFD** | Duplex Feature Downsampling | High-frequency boundary loss (aliasing) during downsampling |
| **BFF** | Bidirectional Feature Fusion | Background leaf clutter propagating through cross-scale fusion |
| **GPL** | Geometric Prior Loss | Box distortion and aspect-ratio drift under heavy occlusion |

On the GC2026 citrus-orchard benchmark, SSD-DEIM reaches **68.74% AP** (**58.96% AP<sub>s</sub>**) with **16.1M parameters** and **40.1 GFLOPs** — the best accuracy in the comparison at roughly a quarter of the compute budget of the strongest baseline.

### Headline results (GC2026)

![Accuracy–efficiency trade-off](figures/sota_3d_plot.png)

> **Figure 1.** SSD-DEIM sits on the Pareto front in accuracy (AP), throughput (FPS), and parameter count.

---

## Results

### Table 1 — Cross-benchmark comparison

All numbers are mean ± standard deviation over 6 independent trials (α = 0.05).

| Model | Source | GFLOPs | Params (M) | FPS | GC2026 AP | GC2026 AP<sub>s</sub> | MinneApple AP | MinneApple AP<sub>s</sub> | VisDrone2019 AP | VisDrone2019 AP<sub>s</sub> |
|-------|--------|-------:|-----------:|----:|----------:|----------------------:|--------------:|--------------------------:|----------------:|----------------------------:|
| Cascade R-CNN | TPAMI'19 | 236.1 | 69.3 | 13.7 | 54.26±0.78 | 48.67±0.66 | 39.93±0.91 | 33.69±0.49 | 24.45±0.81 | 15.94±0.46 |
| RT-DETR | CVPR'24 | 57.1 | 18.9 | 35.3 | 57.77±0.35 | 49.40±0.33 | 42.24±0.36 | 34.96±0.31 | 28.20±0.55 | 22.50±0.28 |
| YOLOv10 | NeurIPS'24 | 63.4 | 16.4 | 41.8 | 61.63±0.72 | 51.10±0.38 | 43.95±0.66 | 36.71±0.63 | 25.44±0.39 | 17.72±0.45 |
| YOLOv13 | arXiv'25 | 199.2 | 64.0 | 47.3 | 63.59±0.27 | 56.17±0.19 | 47.33±0.41 | 41.32±0.21 | 29.83±0.39 | 23.34±0.33 |
| FBRT-YOLO | AAAI'25 | 186.3 | 23.2 | 40.6 | 65.23±0.66 | 55.56±0.40 | 45.61±0.53 | 39.91±0.37 | 29.37±0.59 | 24.11±0.44 |
| DEIM (baseline) | CVPR'25 | 56.9 | 16.2 | 48.5 | 62.17±0.55 | 54.72±0.63 | 44.32±0.83 | 37.12±0.60 | 28.95±0.46 | 24.52±0.37 |
| PASTA-YOLO | ICASSP'26 | 159.3 | 21.0 | 67.5 | 66.55±0.38 | 57.31±0.29 | 46.18±0.49 | 40.57±0.41 | 31.11±0.76 | 25.53±0.35 |
| **SSD-DEIM** | **Ours** | **40.1** | **16.1** | **56.7** | **68.74±0.24** | **58.96±0.28** | **47.82±0.51** | **42.13±0.41** | **30.87±0.37** | **25.90±0.29** |

**Takeaways**

- **Best accuracy on GC2026.** SSD-DEIM improves over DEIM by **+6.57 AP** and **+4.24 AP<sub>s</sub>**, and over PASTA-YOLO by **+2.19 AP** and **+1.65 AP<sub>s</sub>**.
- **A fraction of the compute.** At **40.1 GFLOPs** it uses **74.8% fewer FLOPs** than PASTA-YOLO (159.3 GFLOPs) while scoring higher.
- **Transfers without adaptation.** On MinneApple it reaches **47.82% AP** (+3.50 over DEIM) with no target-domain tuning.
- **Not orchard-specific.** On the general small-object VisDrone2019 benchmark it holds **30.87% AP** and leads on small targets with **AP<sub>s</sub> = 25.90%**.

### Qualitative results

![Detection comparison](figures/detection_comparison.jpg)

> **Figure 2.** Green boxes are ground truth, red boxes are predictions. SSD-DEIM holds up better under dense occlusion and on small targets.

![Feature heatmaps](figures/heatmap_comparison.jpg)

> **Figure 3.** Feature activation maps. SSD-DEIM concentrates response on the fruit and suppresses leaf clutter, which is the intended effect of DFD and BFF.

### Ablation (GC2026)

> **Table 2.** Component ablation. All rows include dense one-to-one matching.

| Dense O2O | DFD | BFF | GPL | GFLOPs | AP | AP<sub>s</sub> |
|:---------:|:---:|:---:|:---:|--------:|----:|----------------|
| ✓ | | | | 31.2 | 62.62 | 54.54 |
| ✓ | ✓ | | | 34.2 | 64.14 | 56.31 |
| ✓ | | ✓ | | 35.1 | 64.77 | 56.67 |
| ✓ | | | ✓ | 31.2 | 63.91 | 55.56 |
| ✓ | ✓ | ✓ | | 40.1 | 66.83 | 57.92 |
| ✓ | | ✓ | ✓ | 34.1 | 65.76 | 57.13 |
| ✓ | ✓ | ✓ | ✓ | **40.1** | **68.74** | **58.96** |

- **DFD alone:** +1.52 AP / +1.77 AP<sub>s</sub>. Anti-aliasing downsampling preserves early spatial detail.
- **BFF alone:** +2.15 AP / +2.13 AP<sub>s</sub>. Element-wise gating suppresses background leaf patterns.
- **GPL on top of DFD+BFF:** +1.91 AP / +1.04 AP<sub>s</sub>. Aspect-ratio regularization corrects box drift under occlusion.
- **DFD + BFF:** 66.83 AP (+4.21 over the baseline), indicating strong synergy between detail preservation and noise-aware fusion.

---

## Method

![Overall architecture](figures/overall_architecture.jpg)

> **Figure 4.** SSD-DEIM consists of a backbone with DFD, a BFF neck, and a detection head trained with GPL.

### Why the baseline struggles

Dense agricultural scenes expose three weaknesses that generic detectors do not handle well:

1. **Chromatic camouflage.** Foreground and background are close in color space (ΔE ≈ 28.5), so early features carry little discriminative signal.
2. **High spatial clustering.** An image can contain 40+ instances, and overlaps are frequent. NMS then removes valid neighbors.
3. **Extreme small scale.** Distant fruit is often under 32×32 pixels, and repeated downsampling leaves little signal to detect.

Dense one-to-one matching eases the supervision sparsity, but three architectural bottlenecks remain: aliasing in downsampling, unconstrained cross-scale fusion that spreads background noise, and regression losses that distort boxes under occlusion. Each module below targets one of them.

### 1. Duplex Feature Downsampling (DFD)

![DFD module](figures/dfd_module.jpg)

> **Figure 5.** Two progressive downsampling stages, each with a spatial-filter branch and a spatial-rearrange branch, cross-modulated by BFE.

DFD keeps both continuous contours and discrete grid structure during downsampling:

- **Two progressive stages** reduce resolution step by step, each fusing complementary operators.
- **Spatial-filter branch:** 3×3 convolution, 7×7 large-kernel convolution, and max pooling, aimed at low-frequency continuous contours.
- **Spatial-rearrange branch:** depthwise separable convolution plus PixelUnshuffle, preserving high-frequency grid structure.
- **Bidirectional feature enhancement (BFE):** SE channel attention produces a weight for each branch; each branch is then modulated by the other branch's weight, and the two are concatenated.

$$
a_1 = \sigma\big(\mathrm{SE}(F_1)\big), \qquad a_2 = \sigma\big(\mathrm{SE}(F_2)\big)
$$

$$
F_{\text{out}} = \Big[\,F_1 \odot (1 + a_2),\;\; F_2 \odot (1 + a_1)\,\Big]_c
$$

Here $\mathrm{SE}(\cdot)$ is squeeze-and-excitation channel attention, $\sigma$ is the sigmoid function, $\odot$ is element-wise multiplication, and $[\cdot,\cdot]_c$ denotes concatenation along the channel dimension.

### 2. Bidirectional Feature Fusion (BFF)

BFF pairs BFE with a C2f-PCGU structure to fuse features across scales without dragging background noise along:

- **BFE instead of plain concatenation.** Channel stacking duplicates redundant information and propagates leaf clutter; BFE reweights channels before concatenation.
- **Partial Convolution Gated Unit (PCGU).**
  - *Channel partition:* 1/4 of the channels are active and 3/4 pass through unchanged, so spatial filtering runs on roughly 13/16 of the original compute.
  - *Gated linear unit:* a per-pixel gate amplifies target-related responses and suppresses background ones.
- **C2f integration.** PCGU is embedded in the C2f block, combining CSP-style gradient diversity with gated filtering.

![PCGU module](figures/pcgu_module.jpg)

> **Figure 6.** The Partial Convolution Gated Unit.

A BFF unit runs as follows: shallow and deep feature maps → BFE dynamic concatenation → 1×1 convolution splitting into a residual path and a stack of PCGU blocks → aggregation of PCGU intermediates → merge with the residual → 1×1 convolution output.

### 3. Geometric Prior Loss (GPL)

GPL, also called Focaler-ShapeIoU, combines a shape-aware IoU term with hard-example focusing:

$$
L_{\text{GPL}} = L_{\text{ShapeIoU}} \times F_{\text{Focaler}}
$$

**ShapeIoU** has three parts:

- an **IoU term** weighted by target scale,
- a **shape-aware distance term** — the ratio of center distance to the squared diagonal of the two boxes — which keeps gradients alive for small targets,
- a **shape cost term** that penalizes width/height deviation and regularizes predictions toward the object's geometry.

$$
L_{\text{ShapeIoU}} = 1 - \mathrm{IoU} + \frac{\rho^2(b, b^{gt})}{c^2} + \Omega_{\text{shape}}
$$

**Focaler** reweights training toward hard examples with a tanh-based IoU transform ($\alpha = 0.5$, $\gamma = 0.2$):

$$
F_{\text{Focaler}} = \alpha \cdot \tanh\big(\gamma \cdot (1 - \mathrm{IoU})\big) + (1 - \alpha)
$$

---

## Datasets

### GC2026 citrus orchard

![Dataset statistics](figures/dataset_statistics.jpg)

> **Figure 7.** GC2026 versus COCO2017 on target density, occlusion, and color similarity.

- **Images:** 3,470 after augmentation, from 410 high-resolution orchard photographs
- **Split:** 2,776 train / 347 val / 347 test
- **Why it is hard:** severe color camouflage (ΔE ≈ 28.5), more than 40 instances per image, many targets below 32×32 pixels, and frequent mutual occlusion
- **Label density:** up to 84 positives per image, far above generic detection benchmarks

![Dense matching](figures/dense_matching.jpg)

> **Figure 8.** Positive-sample distribution of dense one-to-one matching across scenes.

### Other benchmarks

| Dataset | Images | Scene | Role |
|---------|-------:|-------|------|
| MinneApple | 1,000 | Apple orchard | Cross-domain generalization |
| VisDrone2019 | 10,209 | UAV aerial | General small-object detection |

---

## Quick Start

### Requirements

```text
Python >= 3.8
PyTorch >= 2.0
torchvision >= 0.15
numpy >= 1.24
opencv-python >= 4.8
pycocotools >= 2.0
tqdm >= 4.65
wandb >= 0.15          # optional, training visualization
tensorboard >= 2.14    # optional, training visualization
```

### Installation

```bash
git clone https://github.com/unratedaadi/Preserving-Multi-Scale-Fidelity-and-Geometric-Priors-for-Dense-Camouflaged-Small-Object-Detection.git
cd Preserving-Multi-Scale-Fidelity-and-Geometric-Priors-for-Dense-Camouflaged-Small-Object-Detection
pip install -r requirements.txt
```

### Data layout

Place the datasets as follows (all annotations in COCO format):

```text
datasets/
├── GC2026/
│   ├── images/
│   │   ├── train/
│   │   ├── val/
│   │   └── test/
│   └── annotations/
│       ├── train.json
│       ├── val.json
│       └── test.json
├── MinneApple/
│   ├── images/
│   └── annotations/
└── VisDrone2019/
    ├── images/
    └── annotations/
```

### Training

```bash
# Default configuration on GC2026
python tools/train.py --config configs/ssd_deim_gc2026.py

# Pin one GPU and the batch size
python tools/train.py \
    --config configs/ssd_deim_gc2026.py \
    --gpus 0 \
    --batch-size 16

# Resume from a checkpoint
python tools/train.py \
    --config configs/ssd_deim_gc2026.py \
    --resume work_dirs/ssd_deim_gc2026/latest.pth
```

### Evaluation

```bash
# COCO bbox evaluation on the validation split
python tools/eval.py \
    --config configs/ssd_deim_gc2026.py \
    --checkpoint work_dirs/ssd_deim_gc2026/best.pth \
    --eval bbox

# Per-class breakdown
python tools/eval.py \
    --config configs/ssd_deim_gc2026.py \
    --checkpoint work_dirs/ssd_deim_gc2026/best.pth \
    --eval bbox \
    --classwise
```

### Inference and visualization

```bash
# Single image
python tools/infer.py \
    --config configs/ssd_deim_gc2026.py \
    --checkpoint work_dirs/ssd_deim_gc2026/best.pth \
    --input data/demo.jpg \
    --output outputs/

# Directory of images
python tools/infer.py \
    --config configs/ssd_deim_gc2026.py \
    --checkpoint work_dirs/ssd_deim_gc2026/best.pth \
    --input data/test_images/ \
    --output outputs/ \
    --conf-thres 0.3
```

---

## Repository Structure

```text
SSD-DEIM/
├── configs/
│   └── ssd_deim_gc2026.py      # Full GC2026 configuration
├── models/
│   ├── __init__.py
│   ├── ssd_deim.py             # End-to-end wrapper
│   ├── backbone/
│   │   ├── __init__.py
│   │   └── hgnetv2_dfd.py      # HGNetV2 backbone + DFD
│   ├── neck/
│   │   ├── __init__.py
│   │   └── bff_neck.py         # BFF neck
│   ├── head/
│   │   ├── __init__.py
│   │   └── dfine_head.py       # DFINE-style detection head
│   └── losses/
│       ├── __init__.py
│       └── gpl_loss.py         # GPL (Focaler-ShapeIoU)
├── datasets/
│   ├── __init__.py
│   └── gc2026.py               # GC2026 COCO-format dataset
├── utils/
│   ├── __init__.py
│   ├── box_ops.py              # Box operations and IoU
│   ├── matcher.py              # Dense one-to-one matcher
│   └── misc.py                 # LR schedule, parameter counting, etc.
├── tools/
│   ├── train.py
│   ├── eval.py
│   └── infer.py
├── figures/
├── requirements.txt
├── LICENSE
└── README.md
```

---

## Reproduction

### Training hyper-parameters

| Setting | Value |
|---------|-------|
| Optimizer | AdamW |
| Initial LR | 5×10⁻⁴ |
| Weight decay | 1×10⁻⁴ |
| Epochs | 200 |
| Warmup | 5 epochs, linear |
| LR schedule | Cosine annealing to 10⁻⁶ |
| Input resolution | 640×640 |
| Batch size | 16 (4×2080Ti) |
| Augmentation | Mosaic, MixUp, RandomFlip, ColorJitter |
| Matching | Dense one-to-one |

### Steps

1. Install dependencies as described in [Quick Start](#quick-start).
2. Download the datasets and arrange them in the layout above.
3. Train with `tools/train.py`. On 4×2080Ti this takes roughly 2–3 days.
4. Evaluate with `tools/eval.py`.
5. Reported numbers are averages over independent runs; a single run may vary by about ±0.5%.

---

## FAQ

**How do I get GC2026?**
The dataset is available from the authors on request; see the contact details in the paper.

**Can I train on my own data?**
Yes. Convert your annotations to COCO format, mirror an existing dataset class under `datasets/`, and update the paths and class count in the config.

**Does it run on edge devices?**
The architecture is designed with deployment in mind and supports ONNX export and INT8 quantization.

---

## Acknowledgements

This work builds on the open-source [DEIM](https://github.com/ShihuaHuang95/DEIM) codebase (CVPR 2025). We thank its authors for a solid baseline.

---

## Contact

- **Author:** Aaditya Nahar Jain — [GitHub](https://github.com/unratedaadi)
- **Questions:** open a GitHub issue.

---

## License

Released under the [MIT License](LICENSE).
