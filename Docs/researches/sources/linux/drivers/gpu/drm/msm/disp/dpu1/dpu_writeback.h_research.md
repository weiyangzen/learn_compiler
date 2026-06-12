# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_writeback.h

## Purpose
`dpu_writeback.h` declares the DPU writeback connector wrapper and initialization entry point.

## Important APIs/Data Structures
`struct dpu_wb_connector` embeds `struct drm_writeback_connector`, stores the associated writeback encoder in `wb_enc`, and tracks `maxlinewidth`. `to_dpu_wb_conn()` converts a DRM writeback connector pointer to the DPU wrapper. `dpu_writeback_init()` creates the connector for a DRM device and encoder using a supplied format list.

## Control Flow
The header provides only the container conversion helper. All connector setup and job flow live in `dpu_writeback.c`.

## Dependencies
It includes DRM CRTC, file, probe-helper, and writeback headers, plus MSM/DPU headers for KMS and encoder physical writeback integration.

## Integration Points
DPU encoder initialization includes this header to expose a writeback connector. The embedded connector is consumed by DRM writeback atomic helpers, while the stored encoder pointer lets connector callbacks prepare and clean hardware-specific jobs.

## Risks
`to_dpu_wb_conn()` assumes callers pass the embedded writeback connector, not the base `drm_connector` directly. `maxlinewidth` is a hard validation limit and must match the selected writeback hardware catalog entry.

## Test/Build Signals
Compile success validates writeback support availability. Runtime validation is connector registration, correct format advertisement, and atomic writeback checks that enforce dimensions and modifiers before encoder programming.
