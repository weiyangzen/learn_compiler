# Research: sources/linux/drivers/video/fbdev/riva/riva_hw.c

## Purpose
`riva_hw.c` is the low-level RIVA hardware programming layer. It converts fbdev mode parameters into extended RIVA state, computes PLL and FIFO arbitration values, loads fixed PFIFO/PGRAPH/PRAMIN initialization tables, saves and restores extended state, assigns architecture-specific method pointers, and configures surface and cursor behavior for NV3, NV4, and NV10-family chips.

## Important APIs/Data Structures
The externally used APIs are `CalcStateExt()` and `RivaGetConfig()`. `CalcStateExt()` fills `RIVA_HW_STATE` from bpp, width, height, display size, dot clock, and PCI context. `RivaGetConfig()` fills `RIVA_HW_INST` with chip metadata, function pointers, and FIFO object addresses. Important internal structs include `nv3_fifo_info`, `nv3_sim_state`, `nv4_fifo_info`, `nv4_sim_state`, `nv10_fifo_info`, and `nv10_sim_state`, which feed arbitration calculations. It also consumes fixed register arrays from `riva_tbl.h`.

## Control Flow
Probe-time setup calls `RivaGetConfig()`, which dispatches to `nv3GetConfig()`, `nv4GetConfig()`, or `nv10GetConfig()` based on `chip->Architecture`, then fills FIFO object pointers. Mode setting calls `CalcStateExt()`, which computes PLL divisors via `CalcVClock()`, selects architecture-specific arbitration update logic, fills cursor, config, PLL, repaint, pitch, and offset fields, and returns a complete state block. Loading then enters `LoadStateExt()`, which writes common PMC/PTIMER tables, architecture-specific PFIFO/PRAMIN/PGRAPH tables, bpp-specific table overlays, dynamic offset/pitch registers, dual-head/flat-panel registers, PLLs, interrupt bits, and FIFO counters. Saving uses `UnloadStateExt()` to read the same extended fields back.

## Dependencies
The file depends on Linux PCI helpers for nForce companion config reads, local `riva_hw.h` type and MMIO macros, `riva_tbl.h` fixed register tables, and `nv_type.h` chipset constants. It assumes the caller has already mapped all MMIO windows in `RIVA_HW_INST` and set `Architecture`, `Chipset`, and key base pointers. It uses raw MMIO and VGA I/O access without fbdev locking beyond the caller's sequencing.

## Integration Points
`fbdev.c` uses `CalcStateExt()` during `riva_load_video_mode()` and then invokes `par->riva.LoadStateExt()`/`UnloadStateExt()` through function pointers installed here. `nv_driver.c` calls `RivaGetConfig()` after choosing MMIO sub-blocks and CRTC routing. Acceleration in `fbdev.c` depends on FIFO object pointers and `Busy()` installed by this file. Cursor handling depends on `CursorStart`, `CURSOR`, and `ShowHideCursor()`.

## Risks
This file is register-dense and architecture-specific; small offset or table-order changes can make hardware hang or corrupt display state. Arbitration and PLL routines use integer math and heuristic fallbacks, so overflow, divide-by-zero, or unsupported clock ranges can reject or misprogram modes. Integrated nForce code assumes companion PCI devices are present. `LoadStateExt()` writes large fixed sequences with limited error checking, and big-endian paths have specialized constants that need separate build coverage.

## Test/Build Signals
Build signal is successful compilation across little-endian and big-endian configurations using `CONFIG_FB_RIVA`. Runtime signals include `RivaGetConfig()` returning 0 for NV3/NV4/NV10/NV20/NV30 architectures, accepted modes from `CalcStateExt()`, stable mode switches, no FIFO stalls in accelerated fbops, correct cursor visibility and panning, and absence of display corruption under high pixel-clock modes.
