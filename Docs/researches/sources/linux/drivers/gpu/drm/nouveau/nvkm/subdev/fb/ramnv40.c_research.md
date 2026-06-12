# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramnv40.c

## Purpose
Implements NV40 RAM construction and memory-clock reclocking through PLL calculation, CRTC memory-disable sequencing, self-refresh, and BIOS memory reset scripts.

## Important APIs/Data Structures
Data/function tables and macros:
- `nvkm_ram_func nv40_ram_func`
Important functions:
- `nv40_ram_calc`
- `nv40_ram_prog`
- `nv40_ram_tidy`
- `nv40_ram_new_`
- `nv40_ram_new`
Function-table hooks set in this file:
- `calc`
- `prog`
- `tidy`

## Control Flow
Calc parses MCLK PLL data and computes control/coefficient values. Prog detects active CRTCs, waits for vblank, disables CRTC memory access, places RAM in refresh/self-refresh, programs per-partition PLL registers by chipset, exits self-refresh, runs the BIOS memory reset script, and restores CRTC access.

## Dependencies
Local includes and kernel/Nouveau headers used here: `ramnv40.h`, `subdev/bios.h`, `subdev/bios/bit.h`, `subdev/bios/init.h`, `subdev/bios/pll.h`, `subdev/clk/pll.h`, `subdev/timer.h`

## Integration Points
Legacy NV40-family RAM wrappers call `nv40_ram_new_()` with type/size data; this file depends on BIOS bit/init/pll helpers, NV04 PLL calculation, and timer delays.

## Risks
The programming sequence temporarily disrupts display memory access and changes PLLs. Timeout, vblank, or BIOS-script errors can leave displays or memory in an unsafe state.

## Test/Build Signals
Build coverage comes from compiling the Nouveau `nvkm` objects that include this file through `fb/Kbuild` or the fault subdevice build. Runtime validation is hardware-dependent: successful probe, correct VRAM/fault-buffer sizing, clean subdevice init/fini, absence of Nouveau `nvkm_error()` diagnostics, and working modeset/VM-fault paths are the practical signals for this code.
