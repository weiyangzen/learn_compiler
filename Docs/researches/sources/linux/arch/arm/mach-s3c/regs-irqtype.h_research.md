# Research: sources/linux/arch/arm/mach-s3c/regs-irqtype.h

## Purpose
Header that centralizes copyright 2008 Simtec Electronics Ben Dooks <ben@simtec.co.uk> http://armlinux.simtec.co.uk S3C - IRQ detection types..

## Important APIs/Data Structures
- macros/constants: S3C2410_EXTINT_LOWLEV, S3C2410_EXTINT_HILEV, S3C2410_EXTINT_FALLEDGE, S3C2410_EXTINT_RISEEDGE, S3C2410_EXTINT_BOTHEDGE

## Control Flow
There is no runtime logic here; consumers include the file and the preprocessor substitutes its constants and declarations into their own execution paths.

## Dependencies
- dependency surface is primarily other machine headers in the same directory

## Integration Points
- integration is local: nearby machine files include or link this unit to complete board support

## Risks
- These definitions are widely reused by platform code, so an apparently local macro or declaration change can silently skew register addressing, IRQ numbering, or callback contracts across many call sites.
- IRQ constants and wake-source masks are tightly coupled to silicon manuals; off-by-one mistakes tend to fail silently until real hardware interrupt traffic arrives.

## Test/Build Signals
- This file is validated indirectly when dependent translation units compile and when macro users resolve to the expected addresses, IRQs, or declarations.
- Runtime confirmation comes from drivers seeing the expected interrupt lines or register windows on real hardware.
