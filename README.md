# clearcut-models

Model collection curated for **Clearcut** (offline desktop AI Image Upscaler & Background Remover).

Because GitHub rejects regular Git files larger than 100 MB (and free Git LFS is capped at 1 GB), this repository uses a **hybrid layout**:
- Files `< 95 MiB` are committed directly in [`upscaler model/`](upscaler%20model/) and [`background remover model/`](background%20remover%20model/).
- Large files `>= 95 MiB` are hosted in [GitHub Release `v1.0.0-models`](https://github.com/zypherianastrid/clearcut-models/releases/tag/v1.0.0-models) (up to 2 GB per file, direct HTTPS download).

## Upscaler Models (`upscaler model/`)

| Model | File | Format | Size | Storage / Download | Author & License | SHA-256 (first 12) |
| :--- | :--- | :---: | ---: | :--- | :--- | :--- |
| **UltraMix Balanced 4x** | `upscayl-ultramix-balanced-4x.onnx` | `.onnx` | 64.06 MiB | [Git file](upscaler%20model/upscayl-ultramix-balanced-4x.onnx) | Kim2091 / Upscayl (ONNX mirror: notaneimu) — Third-party (refer to upstream Upscayl / Kim2091) | `f66b99d69673` |
| **RealESR General x4 v3** | `realesr-general-x4v3.onnx` | `.onnx` | 4.65 MiB | [Git file](upscaler%20model/realesr-general-x4v3.onnx) | xinntao (Real-ESRGAN) — BSD-3-Clause | `09b757accd74` |
| **RealESR General WDN x4 v3 (PyTorch original)** | `realesr-general-wdn-x4v3.pth` | `.pth` | 4.66 MiB | [Git file](upscaler%20model/realesr-general-wdn-x4v3.pth) | xinntao (Real-ESRGAN) — BSD-3-Clause | `1641f8c4464b` |
| **RealESR General x4 v3 DN50 (WDN blend ONNX)** | `realesr-general-x4v3-dn50.onnx` | `.onnx` | 4.63 MiB | [Git file](upscaler%20model/realesr-general-x4v3-dn50.onnx) | xinntao / Danielmm78 — BSD-3-Clause | `152a44621a79` |
| **AnimeSharp 4x (fp32)** | `4x-AnimeSharp-fp32-opset16.onnx` | `.onnx` | 63.90 MiB | [Git file](upscaler%20model/4x-AnimeSharp-fp32-opset16.onnx) | Kim2091 — CC-BY-NC-SA-4.0 | `da3c91743948` |
| **AnimeSharpV3 2x (fp32)** | `2x-AnimeSharpV3-fp32.onnx` | `.onnx` | 63.92 MiB | [Git file](upscaler%20model/2x-AnimeSharpV3-fp32.onnx) | Kim2091 — CC-BY-NC-SA-4.0 | `2f54305f5b62` |
| **AnimeSharpV4 RCAN 2x (fp16)** | `2x-AnimeSharpV4_RCAN_fp16_op17.onnx` | `.onnx` | 29.82 MiB | [Git file](upscaler%20model/2x-AnimeSharpV4_RCAN_fp16_op17.onnx) | Kim2091 — CC-BY-NC-SA-4.0 | `75af72e9a5bc` |

> Note: `RealESR General WDN x4 v3` does not have an official standalone pure-WDN ONNX export upstream, so both the official PyTorch `.pth` checkpoint and the community 50/50 blend `realesr-general-x4v3-dn50.onnx` are included.

## Background Remover Models (`background remover model/`)

| Model | File | Format | Size | Storage / Download | Author & License | SHA-256 (first 12) |
| :--- | :--- | :---: | ---: | :--- | :--- | :--- |
| **withoutbg stroke-edit (ONNX)** | `withoutbg-open-weights-stroke-edit.onnx` | `.onnx` | 2.39 MiB | [Git file](background%20remover%20model/withoutbg-open-weights-stroke-edit.onnx) | withoutbg — withoutbg-open-weights (custom) | `84851c63c6ce` |
| **BEN2 Base (fp16, 1024x1024)** | `BEN2_Base.onnx` | `.onnx` | 212.60 MiB | [Release asset](https://github.com/zypherianastrid/clearcut-models/releases/download/v1.0.0-models/BEN2_Base.onnx) | PramaLLC — Refer to upstream PramaLLC/BEN2 README | `22cea62108ff` |
| **BEN3 (ONNX)** | `ben3.onnx` | `.onnx` | 411.73 MiB | [Release asset](https://github.com/zypherianastrid/clearcut-models/releases/download/v1.0.0-models/ben3.onnx) | PramaLLC — MIT | `a8aee342cb77` |
| **ISNet General Use (fp32 ONNX)** | `isnet-general-use.onnx` | `.onnx` | 167.96 MiB | [Release asset](https://github.com/zypherianastrid/clearcut-models/releases/download/v1.0.0-models/isnet-general-use.onnx) | xuebinqin / onnx-community — Apache-2.0 (DIS / ISNet upstream) | `8bc7e049e30c` |
| **BiRefNet-V2 Lite DIS5K (fp32 ONNX)** | `BiRefNet-V2_lite-DIS5K_fp32.onnx` | `.onnx` | 137.25 MiB | [Release asset](https://github.com/zypherianastrid/clearcut-models/releases/download/v1.0.0-models/BiRefNet-V2_lite-DIS5K_fp32.onnx) | ZhengPeng7 — DINOv3 / BiRefNet-V2 (see licenses/birefnet-v2-LICENSE-DINOv3.md) | `76ab71c2558d` |
| **withoutbg birefnet-general (ONNX)** | `birefnet-general.onnx` | `.onnx` | 990.39 MiB | [Release asset](https://github.com/zypherianastrid/clearcut-models/releases/download/v1.0.0-models/birefnet-general.onnx) | withoutbg — withoutbg-open-weights (custom, see licenses/) | `28c988df0383` |
| **withoutbg open-weights backbone (ONNX)** | `withoutbg-open-weights-backbone.onnx` | `.onnx` | 334.17 MiB | [Release asset](https://github.com/zypherianastrid/clearcut-models/releases/download/v1.0.0-models/withoutbg-open-weights-backbone.onnx) | withoutbg — withoutbg-open-weights (custom, see licenses/) | `a64ba43cc255` |
| **withoutbg open-weights matting head (ONNX)** | `withoutbg-open-weights.onnx` | `.onnx` | 99.29 MiB | [Release asset](https://github.com/zypherianastrid/clearcut-models/releases/download/v1.0.0-models/withoutbg-open-weights.onnx) | withoutbg — withoutbg-open-weights (custom, see licenses/) | `cd40bdd56770` |

## Third-Party Credits & Licenses

All model weights belong to their respective authors and remain governed by their original upstream licenses. See [`licenses/`](licenses/) for copied upstream license texts and notices (`withoutbg-LICENSE`, `withoutbg-THIRD_PARTY_NOTICES.md`, `birefnet-v2-LICENSE`, `birefnet-v2-LICENSE-DINOv3.md`).

- **AnimeSharp / AnimeSharpV3 / AnimeSharpV4** (`Kim2091`): `CC-BY-NC-SA-4.0`
- **Real-ESRGAN General x4 v3 & WDN** (`xinntao`): `BSD-3-Clause`
- **BEN2** (`PramaLLC`): see upstream `PramaLLC/BEN2`
- **BEN3** (`PramaLLC`): `MIT`
- **ISNet** (`xuebinqin` / `onnx-community`): `Apache-2.0`
- **BiRefNet-V2 Lite** (`ZhengPeng7`): see `licenses/birefnet-v2-LICENSE-DINOv3.md`
- **withoutbg open-weights** (`withoutbg`): see `licenses/withoutbg-LICENSE` and `licenses/withoutbg-THIRD_PARTY_NOTICES.md`
