# Research: sources/linux/arch/arm/mach-s3c/regs-usb-hsotg-phy-s3c64xx.h

## Purpose
Header that centralizes copyright 2008 Openmoko, Inc. Copyright 2008 Simtec Electronics http://armlinux.simtec.co.uk Ben Dooks <ben@simtec.co.uk>.

## Important APIs/Data Structures
- macros/constants: __PLAT_S3C64XX_REGS_USB_HSOTG_PHY_H, S3C_HSOTG_PHYREG, S3C_PHYPWR, S3C_PHYPWR_NORMAL_MASK, S3C_PHYPWR_OTG_DISABLE, S3C_PHYPWR_ANALOG_POWERDOWN, SRC_PHYPWR_FORCE_SUSPEND, S3C_PHYCLK, S3C_PHYCLK_MODE_USB11, S3C_PHYCLK_EXT_OSC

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
