# Research: sources/linux/arch/arm/mach-s3c/regs-irq-s3c64xx.h

## Purpose
Header that centralizes copyright 2008 Openmoko, Inc. Copyright 2008 Simtec Electronics http://armlinux.simtec.co.uk Ben Dooks <ben@simtec.co.uk>.

## Important APIs/Data Structures
- macros/constants: __ASM_ARCH_REGS_IRQ_H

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
