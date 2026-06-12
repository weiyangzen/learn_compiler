# Research: sources/linux/arch/arm/mach-omap1/sleep.S

## Purpose
Implements the low-level SRAM-resident suspend routines for OMAP1510 and OMAP1610. These routines execute the final hardware transition into deep sleep and resume directly after wakeup.

## Important APIs/data structures
- `omap1510_cpu_suspend` / `omap1610_cpu_suspend`: assembly entry points called from `pm.c`.
- `omap1510_cpu_suspend_sz` / `omap1610_cpu_suspend_sz`: exported size symbols used when copying the code into SRAM.
- Constants from `pm.h` such as `SELF_REFRESH_MODE`, `IDLE_EMIFS_REQUEST`, `OMAP1510_DEEP_SLEEP_REQUEST`, and `OMAP1610_IDLECT*_SLEEP_VAL`.

## Control flow
Both entry points save general registers to the stack, program traffic-controller and clock-generator registers to place SDRAM/EMIFS and clock domains into low-power states, then execute `mcr p15 ... wait for interrupt`. After wakeup, execution resumes at the next instruction, restoring IDLECT values and any modified memory-controller registers before returning to the caller. The OMAP1610 path additionally drains write cache and inserts a long nop sequence mandated by documented errata.

## Dependencies
Relies on constants and register addresses from `hardware.h`, `iomap.h`, and `pm.h`. It must be copied into executable SRAM before use, because external memory and clocks are being quiesced.

## Integration points
Called indirectly through the `omap_sram_suspend` function pointer prepared in PM/SRAM initialization code. Size symbols are consumed by copy-to-SRAM logic.

## Risks
This code is highly timing-sensitive and intentionally bypasses normal kernel abstractions. The OMAP1510 path includes errata-specific manipulation of `EMIFS_CONFIG`; the OMAP1610 path includes a hardcoded 74-nop resume delay. Any change in ordering, register values, or copied size can make suspend/resume fail catastrophically.

## Test/build signals
Build signals are the exported entry/size symbols linking successfully. Runtime validation is binary: deep sleep must enter and resume without memory corruption or lockup. PM logging in `pm.c` is the main observable companion signal.
