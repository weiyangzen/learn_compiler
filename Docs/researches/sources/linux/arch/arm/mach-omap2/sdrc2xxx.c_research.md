# Research: sources/linux/arch/arm/mach-omap2/sdrc2xxx.c

## Purpose
This file implements OMAP2xxx SDRC timing support, especially DLL-mode discovery and runtime SDRC retuning during CORE DPLL frequency changes.

## Important APIs/data structures
- `struct memory_timings mem_timings` stores SDR/DDR type, DLL mode, slow/fast DLL control words, and base chip select.
- `omap2xxx_sdrc_dll_is_unlocked()` reports whether the controller is running in unlock mode.
- `omap2xxx_sdrc_reprogram()` selects slow or fast DLL control based on CORE clock source and invokes SRAM code to reprogram SDRC atomically.
- `omap2xxx_sdrc_init_params()` discovers memory type, base chip select, current DLL mode, and computes slow/fast DLL control words.

## Control flow
Initialization calls `omap2xxx_sdrc_init_params()` to inspect SDRC mode registers, determine whether the memory is DDR, derive the relevant DLL control state from DLLA/DLLB, and populate `mem_timings`. During clock changes, the clock framework calls `omap2xxx_sdrc_reprogram()`, which writes PRCM voltage-setup timing, executes `omap2_sram_reprogram_sdrc()` from SRAM with interrupts disabled, and updates `curr_perf_level`.

## Dependencies
- Depends on `soc.h`, `iomap.h`, `common.h`, `prm2xxx.h`, `clock.h`, `sdrc.h`, and `sram.h`.
- Uses SRAM helper functions for reprogramming because SDRAM timing changes cannot safely execute from normal DDR-backed code.

## Integration points
- The clock framework invokes `omap2xxx_sdrc_reprogram()` when CORE DPLL rate changes.
- `sdrc.c` provides the mapped SDRC base and common SDRC setup consumed here.

## Risks
- This code is highly timing-sensitive and temporarily disables interrupts while programming SDRC.
- Comments explicitly note that DDR may be offline and normal C ABI assumptions are relaxed during SRAM helpers.
- The logic contains OMAP2422-specific chip-select behavior and lock/unlock-mode compensation that must stay hardware-accurate.

## Test/build signals
- Compile-time signal through linkage with SRAM helpers and clock framework users.
- Runtime signal through stable SDRAM operation across CORE clock transitions on OMAP2xxx hardware.
