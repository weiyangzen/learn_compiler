# Research: sources/linux/arch/arm/mach-s3c/irqs-s3c64xx.h

## Purpose
Header that centralizes linux/arch/arm/mach-s3c64xx/include/mach/irqs.h Copyright 2008 Openmoko, Inc. Copyright 2008 Simtec Electronics Ben Dooks <ben@simtec.co.uk>.

## Important APIs/Data Structures
- macros/constants: __ASM_MACH_S3C64XX_IRQS_H, S3C_IRQ_OFFSET, S3C_IRQ, IRQ_VIC0_BASE, IRQ_VIC1_BASE, S3C64XX_IRQ_VIC0, S3C64XX_IRQ_VIC1, IRQ_EINT0_3, IRQ_EINT4_11, IRQ_RTC_TIC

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
