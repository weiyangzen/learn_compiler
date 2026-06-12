# Research: sources/linux/arch/arm/mach-s3c/pm-core-s3c64xx.h

## Purpose
Header that centralizes copyright 2008 Openmoko, Inc. Copyright 2008 Simtec Electronics Ben Dooks <ben@simtec.co.uk> http://armlinux.simtec.co.uk.

## Important APIs/Data Structures
- macros/constants: __MACH_S3C64XX_PM_CORE_H, s3c_irqwake_eintallow, s3c_irqwake_intallow

## Control Flow
There is no runtime logic here; consumers include the file and the preprocessor substitutes its constants and declarations into their own execution paths.

## Dependencies
- include dependencies: <linux/serial_s3c.h>, <linux/delay.h>, "regs-gpio.h", "regs-clock.h", "map.h"
- relies on Linux MMIO accessors and SoC virtual/physical address macros

## Integration Points
- integration is local: nearby machine files include or link this unit to complete board support

## Risks
- These definitions are widely reused by platform code, so an apparently local macro or declaration change can silently skew register addressing, IRQ numbering, or callback contracts across many call sites.
- Register save/restore order matters; mismatched sequencing can leave clocks, wake masks, or interrupt controllers in a partially restored state.
- IRQ constants and wake-source masks are tightly coupled to silicon manuals; off-by-one mistakes tend to fail silently until real hardware interrupt traffic arrives.

## Test/Build Signals
- This file is validated indirectly when dependent translation units compile and when macro users resolve to the expected addresses, IRQs, or declarations.
