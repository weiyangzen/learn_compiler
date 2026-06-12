# Research: sources/linux/arch/arm/mach-s3c/regs-sys-s3c64xx.h

## Purpose
Header that centralizes copyright 2008 Openmoko, Inc. Copyright 2008 Simtec Electronics Ben Dooks <ben@simtec.co.uk> http://armlinux.simtec.co.uk.

## Important APIs/Data Structures
- macros/constants: __MACH_S3C64XX_REGS_SYS_H, S3C_SYSREG, S3C64XX_AHB_CON0, S3C64XX_AHB_CON1, S3C64XX_AHB_CON2, S3C64XX_SDMA_SEL, S3C64XX_OTHERS, S3C64XX_OTHERS_USBMASK, S3C64XX_OTHERS_SYNCMUXSEL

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
