# Research: sources/linux/arch/arm/mach-omap2/sram242x.S

## Purpose
Assembly routines copied into internal SRAM for OMAP242x. They perform DDR/DLL/PRCM transitions while external SDRAM access is unsafe, so callers can change frequency, refresh, and voltage without taking TLB or SDRAM faults.

## Important APIs/Data Structures
Notable callable symbols: `base`, `on`, `OMAP2420_CM_REGADDR`, `OMAP242X_SDRC_REGADDR`, `OMAP2_L4_IO_ADDRESS`, `speed`, `state`, `uS`.

## Control Flow
The file exposes SRAM entry points ``omap242x_sram_ddr_init`, `omap242x_sram_ddr_init_sz`, `omap242x_sram_reprogram_sdrc`, `omap242x_sram_reprogram_sdrc_sz`, `omap242x_sram_set_prcm`, `omap242x_sram_set_prcm_sz``. The DDR init path drops frequency/voltage, relocks DLLs, and restores PRCM state; the SDRC reprogram path adjusts refresh and DLL settings around frequency changes; the PRCM path forces DPLL bypass/relock and updates SDRAM timing while the code itself stays in SRAM.

## Dependencies
Direct include dependencies: `linux/linkage.h`, `asm/assembler.h`, `soc.h`, `iomap.h`, `prm2xxx.h`, `cm2xxx.h`, `sdrc.h`. These headers show the main coupling points for this file: Linux core facilities, SoC register descriptions, and sibling machine-layer APIs.

## Integration Points
This file integrates with the surrounding machine layer through the registration or helper symbols it calls/exports.

## Risks
Assembly executes while sdram may be inaccessible, so any accidental extra memory reference or tlb miss can crash the system.

## Test/Build Signals
## Test/build signals
no dedicated self-test hooks are present; validation is mostly build coverage plus boot-time exercise on matching hardware.
