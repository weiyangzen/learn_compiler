# Research: sources/linux/arch/arm/mach-s3c/regs-gpio-s3c64xx.h

## Purpose
Header that centralizes linux/arch/arm/plat-s3c64xx/include/mach/regs-gpio.h Copyright 2008 Openmoko, Inc. Copyright 2008 Simtec Electronics Ben Dooks <ben@simtec.co.uk>.

## Important APIs/Data Structures
- macros/constants: __ASM_PLAT_S3C64XX_REGS_GPIO_H, S3C64XX_GPIOREG, S3C64XX_GPA_BASE, S3C64XX_GPB_BASE, S3C64XX_GPC_BASE, S3C64XX_GPD_BASE, S3C64XX_GPE_BASE, S3C64XX_GPF_BASE, S3C64XX_GPG_BASE, S3C64XX_GPH_BASE

## Control Flow
There is no runtime logic here; consumers include the file and the preprocessor substitutes its constants and declarations into their own execution paths.

## Dependencies
- dependency surface is primarily other machine headers in the same directory

## Integration Points
- integration is local: nearby machine files include or link this unit to complete board support

## Risks
- These definitions are widely reused by platform code, so an apparently local macro or declaration change can silently skew register addressing, IRQ numbering, or callback contracts across many call sites.

## Test/Build Signals
- This file is validated indirectly when dependent translation units compile and when macro users resolve to the expected addresses, IRQs, or declarations.
- Runtime confirmation comes from drivers seeing the expected interrupt lines or register windows on real hardware.
