# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_lm.c

## Purpose
`dpu_hw_lm.c` implements the register programming wrapper for DPU layer mixer blocks. It programs mixer output size, split-left/right mode, border color, alpha blending, v12 source-to-stage routing, color component behavior, and MISR signature capture.

## Important APIs/Data Structures
The exported constructor is `dpu_hw_lm_init()`, which returns a `struct dpu_hw_mixer` populated from a `struct dpu_lm_cfg`. The file binds function pointers in `struct dpu_hw_lm_ops`, including `setup_mixer_out`, `setup_blend_config`, `setup_alpha_out`, `setup_blendstage`, `clear_all_blendstages`, `setup_border_color`, `setup_misr`, and `collect_misr`. Internal helpers include `_stage_offset()` for catalog-defined blend-stage offsets and `_set_staged_sspp()` for v12 pipe/rect-to-source-select encoding.

## Control Flow
Initialization skips mixers without a pingpong peer, allocates the hardware wrapper with `drmm_kzalloc()`, sets the MMIO base to `addr + cfg->base`, and selects ops by `mdss_ver->core_major_ver`. Older cores use separate alpha registers or pre-v12 combined-alpha encoding; v12 and newer use v12 border registers, source-selection programming, and per-stage color3 bits. Blend-stage setup iterates catalog stages, derives stage offsets, encodes SSPP and multirect records, and writes foreground source selection for each stage.

## Dependencies
The file depends on `dpu_hw_catalog.h` for mixer capabilities and sub-block offsets, `dpu_hw_mdss.h` for enums and color structs, `dpu_hwio.h` and `dpu_hw_util.h` for register access/MISR helpers, and `dpu_kms.h` for DPU logging macros.

## Integration Points
The resource manager and encoder/CRTC commit paths obtain `dpu_hw_mixer` objects and call the ops table to configure layer blending. Plane assignment feeds `struct dpu_hw_stage_cfg` into v12 `setup_blendstage`, while display test/debug paths can invoke MISR setup and collection.

## Risks
Stage offsets are catalog-driven; incorrect `maxblendstages` or `blendstage_base[]` data produces invalid writes or `-EINVAL`. `_set_staged_sspp()` only accepts DMA and VIG pipes, so future pipe classes need explicit encoding. Version checks are central: using v12 ops on older register layouts or older ops on v12 hardware would misprogram alpha and source-selection registers.

## Test/Build Signals
Build coverage requires this file to compile with the DPU catalog structures and MDSS version fields. Runtime signals include visible plane blending, split mixer behavior, border-color-only stages, and successful MISR reads after `setup_misr()`.
