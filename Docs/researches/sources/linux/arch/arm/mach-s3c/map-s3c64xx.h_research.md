# Research: sources/linux/arch/arm/mach-s3c/map-s3c64xx.h

## Purpose
Header that centralizes copyright 2008 Openmoko, Inc. Copyright 2008 Simtec Electronics http://armlinux.simtec.co.uk Ben Dooks <ben@simtec.co.uk>.

## Important APIs/Data Structures
- macros/constants: __ASM_ARCH_MAP_H, S3C64XX_PA_XM0CSN0, S3C64XX_PA_XM0CSN1, S3C64XX_PA_XM0CSN2, S3C64XX_PA_XM0CSN3, S3C64XX_PA_XM0CSN4, S3C64XX_PA_XM0CSN5, S3C64XX_PA_HSMMC, S3C64XX_PA_HSMMC0, S3C64XX_PA_HSMMC1

## Control Flow
There is no runtime logic here; consumers include the file and the preprocessor substitutes its constants and declarations into their own execution paths.

## Dependencies
- include dependencies: "map-base.h", "map-s3c.h"

## Integration Points
- integration is local: nearby machine files include or link this unit to complete board support

## Risks
- These definitions are widely reused by platform code, so an apparently local macro or declaration change can silently skew register addressing, IRQ numbering, or callback contracts across many call sites.

## Test/Build Signals
- This file is validated indirectly when dependent translation units compile and when macro users resolve to the expected addresses, IRQs, or declarations.
- Runtime confirmation comes from drivers seeing the expected interrupt lines or register windows on real hardware.
