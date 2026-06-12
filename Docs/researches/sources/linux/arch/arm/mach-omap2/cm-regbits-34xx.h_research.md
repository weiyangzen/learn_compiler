# Research: sources/linux/arch/arm/mach-omap2/cm-regbits-34xx.h

## Purpose
This header defines OMAP3430 and AM35xx CM bitfields used by OMAP3 clock-management code. It captures idle-state bits, clockdomain control masks, and policy values for `CLKSTCTRL`.

## Important APIs/Data Structures
There are no functions or data structures. Important macros include `OMAP3430_ST_*` idle bits, `OMAP3430_CLKTRCTRL_*` masks for multiple clockdomains, USB-host and peripheral-specific status bits, and the policy constants `OMAP34XX_CLKSTCTRL_DISABLE_AUTO`, `FORCE_SLEEP`, `FORCE_WAKEUP`, and `ENABLE_AUTO`.

## Control Flow
This file contributes no executable flow. Consumer code reads registers, isolates fields with these masks, and uses the policy constants when writing clockdomain transition state.

## Dependencies
It is a standalone definition header used primarily by `cm3xxx.c`, `cm33xx.c`, and OMAP3/AM35xx PRCM code. It complements the OMAP2/3 CM register-offset headers.

## Integration Points
`cm3xxx.c` uses the `CLKSTCTRL` values to implement OMAP3 clockdomain sleep, wakeup, and hardware-supervised idle transitions. `cm33xx.c` also reuses the policy constants for AM33xx-compatible `CLKSTCTRL` semantics.

## Risks
The shared use across OMAP3 and AM33xx-style code means an incorrect constant can break multiple SoC families. Because several masks differ only by domain name, accidental reuse in the wrong register context is easy.

## Test/Build Signals
The header itself has no tests. Correct compilation of `cm3xxx.c` and `cm33xx.c` is the first signal. Runtime signals are accurate OMAP3 module-ready polling and correct clockdomain transition behavior.
