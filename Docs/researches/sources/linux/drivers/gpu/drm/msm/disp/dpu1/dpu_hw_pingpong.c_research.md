# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_pingpong.c

## Purpose
`dpu_hw_pingpong.c` implements pingpong block register programming for command-mode tear-check, autorefresh control, dither programming, DSC handoff controls, and current line/vsync readback.

## Important APIs/Data Structures
`dpu_hw_pingpong_init()` constructs `struct dpu_hw_pingpong` objects and gates callbacks by MDSS major version. Important ops include `enable_tearcheck`, `disable_tearcheck`, `connect_external_te`, `get_line_count`, `disable_autorefresh`, `setup_dither`, `setup_dsc`, `enable_dsc`, and `disable_dsc`. `struct dpu_hw_tear_check`, `struct dpu_hw_pp_vsync_info`, and `struct dpu_hw_dither_cfg` are the key inputs.

## Control Flow
Initialization assigns MMIO and catalog state, then enables TE-related ops only for pre-v5 cores, DSC setup ops only for pre-v7 cores, and dither ops for v3 and newer. TE setup writes sync counters, height, init values, IRQ lines, thresholds, and enables tear check. Autorefresh disable temporarily disconnects external TE, clears autorefresh, polls write-pointer line count until frame transfer is safe or timeout, then reconnects external TE.

## Dependencies
This file depends on Linux polling/delay helpers, DPU catalog and MDSS structs, register access macros, `dpu_kms.h` for timeouts/logging, and `dpu_trace.h` for TE tracepoints.

## Integration Points
Encoders use pingpong ops during command-mode panel setup, autorefresh transitions, DSC enablement, and line-count based waits. Pingpong blocks also link to merge_3d objects through `struct dpu_hw_pingpong`.

## Risks
`dither_depth_map` indexing assumes bitdepth values are below `DITHER_DEPTH_MAP_INDEX`; invalid callers can index out of bounds. Autorefresh polling uses busy delays and timeout constants, so incorrect line counts can delay commits. Version gating must match hardware register layout.

## Test/Build Signals
Build signals include resolving DPU encoder timeout constants and tracepoints. Runtime signals include stable command-mode TE, no autorefresh disable timeout errors, correct dither output, and DSC-enabled display paths on older cores.
