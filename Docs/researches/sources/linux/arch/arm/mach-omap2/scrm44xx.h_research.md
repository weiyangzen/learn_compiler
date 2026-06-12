# Research: sources/linux/arch/arm/mach-omap2/scrm44xx.h

## Purpose
This header defines the OMAP4 SCRM base address and the CLKSETUPTIME register bitfields used when programming sleep-clock setup timing.

## Important APIs/data structures
- `OMAP4_SCRM_BASE` and `OMAP44XX_SCRM_REGADDR()`.
- `OMAP4_SCRM_CLKSETUPTIME` register address macro.
- Field masks/shifts `OMAP4_DOWNTIME_*` and `OMAP4_SETUPTIME_*`.

## Control flow
The file is declarative. SCRM-aware power-management code can use these address and field macros when programming oscillator or wakeup timing around low-power transitions.

## Dependencies
- No direct includes.
- Meant for OMAP4/OMAP5-class PM code that already has SCRM mappings.

## Integration points
- `prm_common.c` creates an `scrm_data` mapping entry for OMAP4/5 device-tree nodes, which is the mapping context this header expects.

## Risks
- The header only defines addresses and fields, not access helpers, so callers must ensure the SCRM mapping is valid.
- Setup/downtime values are timing-sensitive hardware parameters.

## Test/build signals
- Compile-time signal from inclusion in SCRM-aware PM code.
- Runtime signal is stable oscillator/wakeup timing during low-power transitions.
