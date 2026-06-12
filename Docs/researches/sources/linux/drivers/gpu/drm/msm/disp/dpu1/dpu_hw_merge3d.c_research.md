# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_merge3d.c

## Purpose
`dpu_hw_merge3d.c` implements a small register wrapper for DPU merge_3d blocks. These blocks configure 3D blending/merge behavior in the display pipeline.

## Important APIs/Data Structures
The exported constructor is `dpu_hw_merge_3d_init()`, returning `struct dpu_hw_merge_3d`. The ops table currently exposes `setup_3d_mode`, implemented by `dpu_hw_merge_3d_setup_3d_mode()`. The function consumes `enum dpu_3d_blend_mode` and writes `MERGE_3D_MODE` and, when disabling, `MERGE_3D_MUX`.

## Control Flow
Initialization allocates the wrapper with DRM-managed memory, assigns `addr + cfg->base`, stores catalog capabilities, and installs the ops table. Mode setup writes zero to mode and mux registers for `BLEND_3D_NONE`; otherwise it enables mode bit 0 and encodes `mode_3d - 1` starting at bit 1.

## Dependencies
The file depends on DPU catalog definitions, MDSS enum definitions, register access macros from `dpu_hw_util.h` via `dpu_hwio.h`, DPU logging from `dpu_kms.h`, and trace header inclusion.

## Integration Points
Pingpong or encoder paths can hold a `struct dpu_hw_merge_3d` pointer when the display topology includes a merge_3d block. The resource manager initializes these wrappers from catalog entries and exposes their ops to topology programming.

## Risks
The mode encoding assumes `BLEND_3D_NONE` is zero and enabled modes are contiguous. Unsupported modes are not range-checked in this file. The log mask is set to `DPU_DBG_MASK_PINGPONG`, which may group merge_3d logs with pingpong rather than a distinct mask.

## Test/Build Signals
Build coverage requires the catalog merge_3d type and MDSS 3D enum to match. Runtime signals include correct stereo/3D merge behavior and clean disable paths that clear both mode and mux state.
