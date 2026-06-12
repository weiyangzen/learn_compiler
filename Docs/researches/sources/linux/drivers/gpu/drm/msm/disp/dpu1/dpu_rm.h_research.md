# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_rm.h

## Purpose
`dpu_rm.h` declares the DPU resource manager interface and the core data structures used by DPU display setup code to reserve and query hardware blocks.

## Important APIs/Data Structures
`struct dpu_rm` stores arrays of initialized hardware objects for pingpong, mixer, CTL, INTF, WB, CWB, DSPP, merge_3d, DSC, SSPP, and CDM blocks, plus `has_legacy_ctls`. `struct dpu_rm_sspp_requirements` describes plane needs for YUV, scaling, and inline 90-degree rotation. `struct msm_display_topology` describes the requested pipeline shape with counts for LM, INTF, DSPP, DSC, CDM, and a CWB flag. Inline helpers `dpu_rm_get_intf()`, `dpu_rm_get_wb()`, and `dpu_rm_get_sspp()` return direct block pointers by enum index.

## Control Flow
The header does not implement control flow beyond inline array lookups. Callers initialize the manager with `dpu_rm_init()`, reserve a topology with `dpu_rm_reserve()`, retrieve assigned resources with `dpu_rm_get_assigned_resources()`, and release resources through `dpu_rm_release()` or `dpu_rm_release_all_sspp()`.

## Dependencies
It depends on `msm_kms.h` for DRM/KMS integration and `dpu_hw_top.h` for DPU hardware block enums and bounds such as `PINGPONG_MAX`, `LM_MAX`, and `SSPP_MAX`.

## Integration Points
This header is the public contract between the DPU KMS/encoder/plane code and the resource manager implementation. Topology producers fill `msm_display_topology`; encoders and CRTCs consume assigned block arrays; plane assignment code uses the SSPP requirement API.

## Risks
The inline getters assume valid enum ranges and do not perform bounds checks. The array sizes are tied directly to enum gaps and catalog IDs, so enum/catalog drift can cause invalid indexing. `struct msm_display_topology` is small but semantically dense; incorrect counts can reserve an impossible or under-provisioned pipeline.

## Test/Build Signals
Compile success validates that DPU enum bounds and hardware struct declarations remain visible. Runtime validation comes from successful `dpu_rm_init()` and atomic modesets that reserve/release resources without CRTC-ID leaks in `dpu_rm_print_state()`.
