# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_dspp.c

## Purpose
`dpu_hw_dspp.c` implements DSPP color-processing hardware setup for PCC and gamma correction. It initializes per-DSPP hardware objects and provides ops only for sub-blocks present in the catalog.

## Important APIs/Data Structures
The exported API is `dpu_hw_dspp_init()`. Internal ops are `dpu_setup_dspp_pcc()` and `dpu_setup_dspp_gc()`. PCC consumes `struct dpu_hw_pcc_cfg`; gamma correction consumes `struct dpu_hw_gc_lut`, including three 512-entry component tables and flags such as `PGC_8B_ROUND`.

## Control Flow
Initialization validates the mapped address, allocates the object, sets the base and debug mask, stores catalog caps, and installs PCC/GC ops based on nonzero sub-block base offsets. PCC setup disables when config is NULL, otherwise writes all RGB coefficient matrix entries and enables PCC. GC setup disables when LUT is NULL, otherwise resets component indices, streams all table entries to component LUT registers, swaps the LUT, and enables GC with optional 8-bit rounding.

## Dependencies
The file depends on DRM managed allocation, DPU register I/O, catalog DSPP sub-block data, LM/DSPP headers, and DPU debug definitions.

## Integration Points
Color management code can call DSPP ops to program panel color correction and gamma correction. CTL has DSPP flush support, including sub-block flush bits on DPU 7+, to latch these programming changes.

## Risks
The code logs and returns when catalog sub-block bases are zero, so callers must check op availability. Gamma programming writes 512 entries for each component, making interrupted or incorrectly ordered calls visible as color errors. The implementation assumes LUT arrays are fully populated.

## Test/Build Signals
Build validates DSPP config and ops. Runtime signals include color-management property changes taking effect, no invalid-base errors for supported DSPPs, and correct PCC/GC behavior verified by visual output or hardware/MISR tests.
