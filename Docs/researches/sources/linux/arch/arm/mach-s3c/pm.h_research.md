# Research: sources/linux/arch/arm/mach-s3c/pm.h

## Purpose
Header that centralizes copyright (c) 2004 Simtec Electronics http://armlinux.simtec.co.uk Written by Ben Dooks, <ben@simtec.co.uk>.

## Important APIs/Data Structures
- exported declarations: s3c_pm_init, s3c64xx_pm_init, s3c_irqwake_intmask, s3c_irqwake_eintmask, void, int, s3c_pm_flags, s3c_irq_wake
- data structures: device
- macros/constants: s3c_irq_wake, s3c_cpu_resume, s3c_irqext_wake

## Control Flow
There is no runtime logic in the header itself. Its flow effect comes from callers including it, then invoking declarations such as s3c_pm_init, s3c64xx_pm_init, s3c_irqwake_intmask, s3c_irqwake_eintmask, void or expanding its macros at compile time.

## Dependencies
- include dependencies: "pm-common.h"

## Integration Points
- included by peer machine files that call or implement: s3c_pm_init, s3c64xx_pm_init, s3c_irqwake_intmask, s3c_irqwake_eintmask, void, int, s3c_pm_flags, s3c_irq_wake

## Risks
- These definitions are widely reused by platform code, so an apparently local macro or declaration change can silently skew register addressing, IRQ numbering, or callback contracts across many call sites.
- IRQ constants and wake-source masks are tightly coupled to silicon manuals; off-by-one mistakes tend to fail silently until real hardware interrupt traffic arrives.

## Test/Build Signals
- This file is validated indirectly when dependent translation units compile and when macro users resolve to the expected addresses, IRQs, or declarations.
