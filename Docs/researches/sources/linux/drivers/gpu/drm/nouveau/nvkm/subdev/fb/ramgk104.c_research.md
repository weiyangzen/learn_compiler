# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramgk104.c

## Purpose
Implements the large GK104/Kepler RAM reclocking and training path, including GDDR5/SDDR3 timing calculation, PLL calculation, PMU-script programming, and training-result handling.

## Important APIs/Data Structures
Data/function tables and macros:
- `nvkm_ram_func gk104_ram`
- `gk104_ram`
- `ram_nuts`
Important functions:
- `gk104_ram_train`
- `r1373f4_init`
- `r1373f4_fini`
- `gk104_ram_nuts`
- `gk104_ram_calc_gddr5`
- `nvkm_sddr3_dll_reset`
- `nvkm_sddr3_dll_disable`
- `gk104_ram_calc_sddr3`
- `gk104_ram_calc_data`
- `gk104_calc_pll_output`
- `gk104_pll_calc_hiclk`
- `gk104_ram_calc_xits`
- `gk104_ram_calc`
- `gk104_ram_prog_0`
- `gk104_ram_prog`
- `gk104_ram_tidy`
- `gk104_ram_train_type`
- `gk104_ram_train_init_0`
- `gk104_ram_train_init`
- `gk104_ram_init`
- `gk104_ram_ctor_data`
- `gk104_ram_dtor`
- `gk104_ram_new_`
- `gk104_ram_new`
Function-table hooks set in this file:
- `calc`
- `dtor`
- `init`
- `probe_fbp`
- `probe_fbp_amount`
- `probe_fbpa_amount`
- `prog`
- `tidy`

## Control Flow
Calc builds target timing data from BIOS RAM maps, timing tables, and PLL data; type-specific helpers compute mode registers; train helpers initialize and run memory training; prog emits register changes through `ramfuc`; tidy releases temporary state. Constructor data setup allocates GK104-specific training/calculation storage.

## Dependencies
Local includes and kernel/Nouveau headers used here: `ram.h`, `ramfuc.h`, `core/option.h`, `subdev/bios.h`, `subdev/bios/init.h`, `subdev/bios/M0205.h`, `subdev/bios/M0209.h`, `subdev/bios/pll.h`, `subdev/bios/rammap.h`, `subdev/bios/timing.h`

## Integration Points
Used by GK104-family FB constructors and later derivative RAM files. It depends on BIOS M0205/M0209/init/pll/rammap/timing data, clock PLL helpers, PMU memx scripting, and the shared GDDR5/SDDR3 calculation helpers.

## Risks
The file coordinates PLL changes, memory training, and mode-register updates. Unsupported BIOS combinations return errors, while subtle register-sequence errors can produce reclocking hangs.

## Test/Build Signals
Build coverage comes from compiling the Nouveau `nvkm` objects that include this file through `fb/Kbuild` or the fault subdevice build. Runtime validation is hardware-dependent: successful probe, correct VRAM/fault-buffer sizing, clean subdevice init/fini, absence of Nouveau `nvkm_error()` diagnostics, and working modeset/VM-fault paths are the practical signals for this code.
