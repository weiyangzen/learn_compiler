# Research: sources/linux/drivers/video/fbdev/nvidia/nv_hw.c

## Purpose
`nv_hw.c` contains low-level NVIDIA/RIVA hardware programming for mode state, clocks, arbitration watermarks, FIFO/PGRAPH initialization, cursor visibility, and display start address. It is the chipset-specific backend used by `nvidia.c` after generic fbdev mode selection.

## Important APIs/Data Structures
Exported APIs are `NVLockUnlock()`, `NVShowHideCursor()`, `NVCalcStateExt()`, `NVLoadStateExt()`, `NVUnloadStateExt()`, and `NVSetStartAddress()`. Internal simulation structures `nv4_fifo_info`, `nv4_sim_state`, `nv10_fifo_info`, and `nv10_sim_state` model memory/display FIFO arbitration. `RIVA_HW_STATE` from `nv_type.h` is the central mode-state record populated, loaded, and unloaded here.

## Control Flow
Clock handling starts in `nvGetClocks()` and `CalcVClock()` or `CalcVClock2Stage()`, which read PLL state and find PLL parameters near the requested dot clock. `NVCalcStateExt()` selects architecture-specific arbitration and display-register values based on bpp, width, height, dot clock, flat panel state, and chipset family. `NVLoadStateExt()` first resets/enables engine blocks, initializes framebuffer memory windows, PRAMIN object contexts, PGRAPH state, and PFIFO state, then writes the requested extended mode registers and marks `par->CurrentState`. `NVUnloadStateExt()` snapshots the current extended state back into a `RIVA_HW_STATE`. `NVSetStartAddress()` updates the CRTC start address for panning.

## Dependencies
The file depends on PCI config access for nForce memory-clock detection, NVIDIA MMIO register macros, VGA MMIO accessors, architecture/chipset constants, and `struct nvidia_par`. It assumes caller-provided register base pointers have already been initialized by `NVCommonSetup()`.

## Integration Points
`nvidia_calc_regs()` in `nvidia.c` calls `NVCalcStateExt()`, `nvidia_write_regs()` calls `NVLoadStateExt()`, cursor code calls `NVShowHideCursor()`, panning calls `NVSetStartAddress()`, and setup code uses `NVLockUnlock()`. Acceleration setup in `nv_accel.c` depends on the PFIFO/PGRAPH/PRAMIN initialization done here.

## Risks
This is register-heavy code with many chipset-specific branches and magic values. Arbitration calculations use integer approximations and heuristics, so incorrect inputs can produce display underruns or snow. Some PCI lookup paths assume domain/bus devices exist and then read config space. Because acceleration, cursor, panning, and suspend/resume all depend on the same saved state fields, small register-state mistakes can propagate across multiple fbdev operations.

## Test/Build Signals
Build signals include successful compilation across NVIDIA architecture branches and nForce PCI paths. Runtime validation should cover mode setting on NV04, NV10, NV20, NV30, and NV40 families, flat panel and CRT paths, cursor show/hide, panning, suspend/resume state unload/load, and accelerated rendering after `NVLoadStateExt()` initializes engine state.
