# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgt215.c

## Purpose
Implements GT215 RAM reclocking, timing calculation, GPIO/PLL control, link training, and initialization for pre-Fermi hardware.

## Important APIs/Data Structures
Data/function tables and macros:
- `nvbios_M0205T M0205T`
- `nvkm_ram_func gt215_ram_func`
- `gt215_ram`
- `T`
Important functions:
- `gt215_link_train_calc`
- `gt215_link_train`
- `gt215_link_train_init`
- `gt215_link_train_fini`
- `gt215_ram_timing_calc`
- `nvkm_sddr2_dll_reset`
- `nvkm_sddr3_dll_disable`
- `nvkm_gddr3_dll_disable`
- `gt215_ram_lock_pll`
- `gt215_ram_gpio`
- `gt215_ram_calc`
- `gt215_ram_prog`
- `gt215_ram_tidy`
- `gt215_ram_init`
- `gt215_ram_dtor`
- `gt215_ram_new`
Function-table hooks set in this file:
- `calc`
- `dtor`
- `init`
- `prog`
- `tidy`

## Control Flow
The path calculates timing and link-training data from BIOS tables, optionally disables DLLs for SDR/GDDR types, locks the memory PLL, emits RAM programming through `ramfuc`, runs link training, and tidies transient state. Constructor reads memory type/size information and allocates GT215-specific state.

## Dependencies
Local includes and kernel/Nouveau headers used here: `ram.h`, `ramfuc.h`, `core/memory.h`, `core/option.h`, `subdev/bios.h`, `subdev/bios/M0205.h`, `subdev/bios/rammap.h`, `subdev/bios/timing.h`, `subdev/clk/gt215.h`, `subdev/gpio.h`

## Integration Points
Used by GT215 FB code and depends on BIOS M0205/rammap/timing data, GT215 clock helpers, GPIO control, core memory helpers, and the PMU memx script interface.

## Risks
This is a register- and board-strapping-heavy reclocking path. GPIO polarity, PLL lock, DLL state, and link training must match the board, or memory access can fail.

## Test/Build Signals
Build coverage comes from compiling the Nouveau `nvkm` objects that include this file through `fb/Kbuild` or the fault subdevice build. Runtime validation is hardware-dependent: successful probe, correct VRAM/fault-buffer sizing, clean subdevice init/fini, absence of Nouveau `nvkm_error()` diagnostics, and working modeset/VM-fault paths are the practical signals for this code.
