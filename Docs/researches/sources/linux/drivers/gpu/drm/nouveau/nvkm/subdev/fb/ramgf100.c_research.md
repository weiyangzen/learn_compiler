# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgf100.c

## Purpose
Implements GF100/Fermi RAM sizing, partition probing, initialization, timing calculation, PMU-script programming, and training cleanup hooks.

## Important APIs/Data Structures
Data/function tables and macros:
- `nvkm_ram_func gf100_ram`
- `gf100_ram`
Important functions:
- `gf100_ram_train`
- `gf100_ram_calc`
- `gf100_ram_prog`
- `gf100_ram_tidy`
- `gf100_ram_init`
- `gf100_ram_probe_fbpa_amount`
- `gf100_ram_probe_fbp_amount`
- `gf100_ram_probe_fbp`
- `gf100_ram_ctor`
- `gf100_ram_new_`
- `gf100_ram_new`
Function-table hooks set in this file:
- `calc`
- `init`
- `probe_fbp`
- `probe_fbp_amount`
- `probe_fbpa_amount`
- `prog`
- `tidy`

## Control Flow
The constructor probes FB partitions and VRAM amount, builds `struct nvkm_ram`, and records partition count. Init enables memory-training state. Calc reads BIOS RAM map/timing/PLL data and prepares a target `ram->next`; prog emits the prepared sequence through `ramfuc`; tidy releases transient calculation state.

## Dependencies
Local includes and kernel/Nouveau headers used here: `ram.h`, `ramfuc.h`, `core/option.h`, `subdev/bios.h`, `subdev/bios/pll.h`, `subdev/bios/rammap.h`, `subdev/bios/timing.h`, `subdev/clk.h`, `subdev/clk/pll.h`

## Integration Points
Used by `gf100_fb` and derived FB function tables. It depends on BIOS rammap/timing/pll tables, clock PLL helpers, the PMU memx interface, and GDDR/SDDR mode-register calculators declared in `ram.h`.

## Risks
This is a high-risk reclocking path: BIOS table interpretation, partition amount probing, PLL math, and training writes are all hardware-specific and failures can corrupt memory access.

## Test/Build Signals
Build coverage comes from compiling the Nouveau `nvkm` objects that include this file through `fb/Kbuild` or the fault subdevice build. Runtime validation is hardware-dependent: successful probe, correct VRAM/fault-buffer sizing, clean subdevice init/fini, absence of Nouveau `nvkm_error()` diagnostics, and working modeset/VM-fault paths are the practical signals for this code.
