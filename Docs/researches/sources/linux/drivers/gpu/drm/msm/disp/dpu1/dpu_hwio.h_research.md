# Research: sources/linux/drivers/gpu/drm/msm/disp/dpu1/dpu_hwio.h

## Purpose
`dpu_hwio.h` centralizes MDP top-level register offsets and bitfield masks used by DPU hardware wrappers.

## Important APIs/Data Structures
The file defines offsets for interrupt registers, split display controls, DSPP LUT access, danger/safe status, hardware events, watchdog timers, clock control/status registers, interface reset/mux controls, DCE selection, DP PHY interface selection, and top snapshot ranges. DP PHY selection masks use `GENMASK()` for packed field programming.

## Control Flow
There is no executable flow. Constants are consumed by register wrappers such as `dpu_hw_top.c` and KMS snapshot code.

## Dependencies
It includes `dpu_hw_util.h`, giving users access to register read/write helpers along with the offsets.

## Integration Points
`dpu_hw_top.c` uses split, status, watchdog, audio, and DP PHY offsets. `dpu_kms.c` uses `MDP_PERIPH_TOP0` and `MDP_PERIPH_TOP0_END` to split MDP top snapshot blocks on newer hardware. Other wrappers include this header for shared top offsets.

## Risks
These constants map directly to hardware registers; incorrect values cause silent misprogramming. Range macros for snapshots must match real register holes or dumps can omit useful state or read invalid areas.

## Test/Build Signals
Compile signals include all consumers resolving the expected macros. Runtime signals include correct top-level routing, status readback, watchdog/vsync behavior, DP PHY mapping, and valid crash/debug snapshots.
