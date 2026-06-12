# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_sspp_v13.c

## Purpose
`dpu_hw_sspp_v13.c` provides the SSPP operation implementations for DPU core major version 13 and newer, where common and per-record register layouts differ from earlier SSPP blocks.

## Important APIs/Data Structures
The exported function is `dpu_hw_sspp_init_v13()`, which fills `struct dpu_hw_sspp_ops`. Internal callbacks mirror the pre-v13 operations: format, rects, source addresses, solid fill, pixel extension, QoS LUT/control, CDP, multirect, and clock-force control. `dpu_hw_sspp_calculate_rect_off()` selects record0 or record1 sub-block base from the catalog.

## Control Flow
Each v13 op computes a record offset from multirect index, then calls common helpers from `dpu_hw_sspp.c` or `dpu_hw_util.c` with v13 offsets. Format setup programs per-record opmode, unpack, format, UBWC control, and error status. Address setup writes all plane addresses and v13 stride packing. Initialization always installs clock-force control and conditionally installs QoS, CSC, multirect, scaler, and CDP based on feature bits.

## Dependencies
The file depends on `dpu_hw_sspp.h` for common structs/helpers, Linux printk, Qualcomm UBWC definitions through included format helpers, and catalog sub-block bases for `sspp_rec0_blk` and `sspp_rec1_blk`.

## Integration Points
`dpu_hw_sspp_init()` delegates to `dpu_hw_sspp_init_v13()` for core major version 13+. Plane update code remains version-neutral because it calls through the same SSPP ops table.

## Risks
Correct operation depends on v13 catalog entries having valid record sub-block bases. Pixel extension v13 only writes C0 and C1/C2 LR/TB registers, so assumptions differ from pre-v13 total-request-pixel programming. Any mismatch between stride packing and hardware expectation can break multi-plane scanout.

## Test/Build Signals
Build signals include successful link against common SSPP helper symbols. Runtime signals include working scanout on v13+ SoCs, correct multirect record programming, QoS writes to common registers, and CDP/clock-force behavior through v13 offsets.
