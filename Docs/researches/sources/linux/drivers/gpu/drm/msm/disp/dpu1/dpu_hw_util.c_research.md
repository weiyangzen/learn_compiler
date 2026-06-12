# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_util.c

## Purpose
`dpu_hw_util.c` provides shared low-level utilities for DPU hardware wrappers: register read/write logging, QSEED3/QSEED3-lite scaler programming, CSC programming, QoS LUT writes, MISR setup/readback, CDP control, clock-force control, and predefined CSC matrices.

## Important APIs/Data Structures
Public functions include `dpu_reg_write()`, `dpu_reg_read()`, `dpu_hw_util_get_log_mask_ptr()`, `dpu_hw_setup_scaler3()`, `dpu_hw_csc_setup()`, `_dpu_hw_get_qos_lut()`, `_dpu_hw_setup_qos_lut()`, `dpu_hw_setup_qos_lut_v13()`, `dpu_hw_setup_misr()`, `dpu_hw_collect_misr()`, `dpu_setup_cdp()`, and `dpu_hw_clk_force_ctrl()`. It defines global CSC configs `dpu_csc_YUV2RGB_601L`, `dpu_csc10_YUV2RGB_601L`, and `dpu_csc10_rgb2yuv_601l`.

## Control Flow
Register writes optionally log when the block mask intersects `dpu_hw_util_log_mask`. Scaler setup programs detail enhancer and LUT banks only when enabled/flagged, then writes phase, preload, source, destination, and opmode registers. QoS LUT lookup selects the first table entry with sufficient fill level or a default zero-fill entry. MISR setup clears status, barriers, and enables frame-count/free-run collection.

## Dependencies
The file depends on MSM/DPU logging, MDSS shared types, catalog QoS/LUT structs, format helpers for CDP decisions, and Linux MMIO primitives.

## Integration Points
SSPP, writeback, layer mixer, top, and pingpong wrappers all call these helpers. Debugfs exposes the log mask pointer. Plane code indirectly relies on scaler, CSC, QoS, CDP, and clock-force helpers through hardware ops.

## Risks
Scaler LUT programming relies on exact buffer lengths and indexes; bad caller data silently skips programming. `dpu_hw_clk_force_ctrl()` returns whether the clock was previously unforced, so callers must interpret it correctly when restoring state. CSC conversion shifts fixed-point coefficients and must match hardware precision.

## Test/Build Signals
Build signals include all hardware wrappers linking against these shared symbols. Runtime signals include correct scaling quality, YUV conversion, QoS levels, MISR capture, CDP behavior for UBWC/tiled formats, and visible register logging when debugfs mask is set.
