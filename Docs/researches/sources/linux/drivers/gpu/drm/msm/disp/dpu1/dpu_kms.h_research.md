# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_kms.h

## Purpose
`dpu_kms.h` declares the DPU KMS private object, global atomic resource state, logging macros, debug helpers, vblank hooks, and clock-rate helper used across DPU display code.

## Important APIs/Data Structures
`struct dpu_kms` embeds `struct msm_kms` and stores DRM device, catalog, UBWC data, MMIO pointers, regulators, interrupt wrapper, performance state, private global state, resource manager, VBIF/MDP wrappers, platform device, runtime PM flag, clocks, bandwidth refcount, and interconnect paths. `struct dpu_global_state` tracks resource ownership arrays for pingpong, mixer, CTL, DSPP, DSC, CDM, SSPP, and CWB. Exported helpers include `dpu_kms_get_existing_global_state()`, `dpu_kms_get_global_state()`, `dpu_debugfs_create_regset32()`, vblank functions, and `dpu_kms_get_clk_rate()`.

## Control Flow
The header has no executable flow, but its private state is central to probe, atomic check, resource allocation, commit, debugfs, and runtime PM control.

## Dependencies
It includes Linux interconnect, DRM driver headers, MSM driver/KMS/MMU/GEM headers, DPU catalog, CTL, LM, interrupts, top, resource manager, and core performance headers.

## Integration Points
Most DPU files access `struct dpu_kms` through `to_dpu_kms()`. Planes use global state and catalog/perf data. Hardware wrappers use DPU logging macros from this header. Debugfs, CRTC, encoder, VBIF, and RM code share the same KMS object.

## Risks
Global resource arrays rely on enum ranges and offsets remaining stable. `DRMID()` assumes objects have a DRM base. `ktime_compare_safe()` wraps ktime arithmetic and should be used only where overflow-safe comparisons are intended.

## Test/Build Signals
Compile signals include successful inclusion by KMS, plane, and hardware wrappers. Runtime signals include coherent global resource ownership across atomic commits, valid clock-rate queries, and safe debug/vblank hooks.
