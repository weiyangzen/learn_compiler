# Research: sources/linux/arch/arm/mach-omap2/sdrc.h

## Purpose
This header defines the public SDRC/SMS interface for OMAP2/3: mapped base globals, inline MMIO helpers, SDRC parameter/timing structures, init prototypes, and the SDRC/SMS register map.

## Important APIs/data structures
- Base globals `omap2_sdrc_base` and `omap2_sms_base`.
- Inline accessors `sdrc_write_reg()`, `sdrc_read_reg()`, `sms_write_reg()`, and `sms_read_reg()`.
- `struct omap_sdrc_params` describing per-rate SDRC timing values.
- `struct memory_timings` used by OMAP2xxx SDRC DLL retuning logic.
- Prototypes `omap2_set_globals_sdrc()`, `omap2_sdrc_init()`, `omap2_sms_restore_context()`, `omap2xxx_sdrc_init_params()`, `omap2xxx_sdrc_dll_is_unlocked()`, and `omap2xxx_sdrc_reprogram()`.
- Extensive register-offset macros for SDRC and SMS blocks.

## Control flow
Most SDRC/SMS runtime MMIO goes through the inline helpers here after `omap2_set_globals_sdrc()` has initialized the bases. OMAP2/3 board code feeds timing tables into `omap2_sdrc_init()`, while clock/PM code calls the OMAP2xxx DLL helpers during CORE DPLL rate changes.

## Dependencies
- Includes `<linux/io.h>`.
- Used by `sdrc.c`, `sdrc2xxx.c`, suspend assembly, and PM support code.

## Integration points
- `sdrc.c` provides base initialization and common SDRC setup.
- `sdrc2xxx.c` uses `struct memory_timings` and many register offsets for DLL retuning.
- `sleep24xx.S` and `sleep34xx.S` reference SDRC register-address macros derived from this header.

## Risks
- The inline accessors do no validation; callers must ensure the SDRC/SMS bases are mapped.
- Register and timing macros are hardware-specific and some values are marked as needing calculation or review.

## Test/build signals
- Strong compile-time signal from broad inclusion across SDRC and PM code.
- Runtime signal through stable SDRAM timing reprogramming and suspend/resume memory handling.
