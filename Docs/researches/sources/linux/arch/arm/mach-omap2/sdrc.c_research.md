# Research: sources/linux/arch/arm/mach-omap2/sdrc.c

## Purpose
This file provides common SMS/SDRC initialization for OMAP2/3, stores mapped SDRC/SMS base pointers, and saves/restores minimal SMS context needed after off-mode transitions.

## Important APIs/data structures
- Global bases: `omap2_sdrc_base` and `omap2_sms_base`.
- `struct omap2_sms_regs` and `sms_context` store saved SMS state.
- `omap2_set_globals_sdrc()` installs mapped SDRC/SMS bases.
- `omap2_sdrc_init()` configures smart-idle behavior, records SDRC timing tables, programs a known SDRC power setting, and saves SMS context.
- `omap2_sms_restore_context()` restores the saved SMS configuration.

## Control flow
Board or SoC init maps SDRC/SMS and calls `omap2_set_globals_sdrc()`. Later, `omap2_sdrc_init()` enables smart-idle on SMS and SDRC, records the chip-select timing tables, programs `SDRC_POWER` with external-clock disable and page-policy settings, and snapshots SMS state. After off-mode or deep sleep, resume code can call `omap2_sms_restore_context()`.

## Dependencies
- Depends on `common.h`, `clock.h`, and `sdrc.h` plus standard kernel MMIO headers.
- Uses the inline `sdrc_*` and `sms_*` accessors from `sdrc.h`.

## Integration points
- OMAP2/3 PM and clock code rely on the mapped globals and saved SMS state.
- `sdrc2xxx.c` and suspend assembly depend on the register definitions and base pointers exposed through `sdrc.h` and initialized here.

## Risks
- Only SMS context is saved here; SDRC state management is split across other code paths and assembly routines.
- The code intentionally avoids setting `PWDENA` because of OMAP34xx erratum 1.150; changing that policy risks memory corruption.

## Test/build signals
- Compile-time signal from linkage with SDRC headers and PM code.
- Runtime signal through successful SDRC/SMS idle configuration and correct SMS restore after low-power exit.
