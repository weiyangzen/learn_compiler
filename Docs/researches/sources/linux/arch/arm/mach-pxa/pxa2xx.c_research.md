# Research: sources/linux/arch/arm/mach-pxa/pxa2xx.c

## Purpose
- Shared helpers for the PXA2xx family. The file currently concentrates on reset-status clearing and SDRAM-row discovery from the memory controller registers.

## Important APIs/Data Structures
- Prominent symbols in this file include `pxa2xx_clear_reset_status`, `pxa2xx_smemc_get_sdram_rows`, `MDCNFG_DRAC2`, `MDCNFG_DRAC0`.

## Control Flow
- Runtime behavior is centered on `pxa2xx_clear_reset_status()`, `pxa2xx_smemc_get_sdram_rows()`.

## Dependencies
- Local dependencies visible in this file are `pxa2xx-regs.h`, `mfp-pxa25x.h`, `generic.h`, `reset.h`, `smemc.h`.
- External dependencies are mostly Linux core headers for `linux/module.h`, `linux/kernel.h`, `linux/device.h`, `linux/io.h`, `pxa2xx-regs.h`, `mfp-pxa25x.h`, `generic.h`, `reset.h`.

## Integration Points
- The integration surface is primarily compile-time: other machine sources include this file's declarations and macros to stay in sync.

## Risks
- The main risk is maintenance drift in old machine code that depends on compile-time constants more than runtime discovery.

## Test/Build Signals
- This file mostly contributes compile-time definitions, so the main signal is clean compilation by the architecture build that includes it.
