# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_intf.h

## Purpose
`dpu_hw_intf.h` declares the DPU interface hardware abstraction. It defines the timing, status, programmable fetch, command-mode, and operation structures used to program physical output interfaces such as DSI and DP.

## Important APIs/Data Structures
`struct dpu_hw_intf_timing_params` carries active size, resolution, porch/sync widths, polarity, colors, skew, widebus/compression flags, and DCE bytes per line. `struct dpu_hw_intf_prog_fetch` configures programmable fetch. `struct dpu_hw_intf_status` reports timing enable, programmable fetch enable, frame count, and line count. `struct dpu_hw_intf_cmd_mode_cfg` holds command-mode compression/widebus flags. `struct dpu_hw_intf_ops` exposes timing, status, pingpong bind, MISR, tearcheck, vsync, autorefresh, and command config operations.

## Control Flow
The header only declares the hardware contract. Callers initialize an INTF object through `dpu_hw_intf_init()` and use ops based on hardware version and interface type.

## Dependencies
It depends on DPU catalog, MDSS, and utility headers, plus MSM format and DPU tearcheck/vsync types used in op signatures. The implementation relies on catalog interface type, base, and interrupt fields.

## Integration Points
Physical video encoders use timing and status ops. Command encoders use tearcheck, external TE, autorefresh, and command config ops. CTL setup binds an INTF into a pipeline, while interrupt handling uses INTF catalog interrupt ids for vsync, underrun, and TE read-pointer events.

## Risks
Many ops are optional and generation/type-specific, especially TE and command-mode config. Timing parameters are low-level and must already reflect split display, DP widebus, DSC, and YUV adjustments before programming.

## Test/Build Signals
Compilation validates users against the shared timing and ops structs. Runtime validation includes successful INTF init for non-`INTF_NONE` catalog entries, correct timing engine enable/status, and expected TE/vsync behavior on DSI/DP outputs.
