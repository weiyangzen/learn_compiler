# Research: sources/linux/arch/arm/mach-s3c/s3c64xx.h

## Purpose
Header that centralizes copyright (c) 2011 Samsung Electronics Co., Ltd. http://www.samsung.com Copyright 2008 Openmoko, Inc. Copyright 2008 Simtec Electronics.

## Important APIs/Data Structures
- exported declarations: s3c6410_init, s3c6410_init_irq, s3c6410_map_io, s3c64xx_dma0_plat_data, s3c64xx_dma1_plat_data, s3c64xx_set_timer_source, s3c64xx_timer_init
- data structures: device_node
- enums: s3c64xx_timer_mode
- macros/constants: __ARCH_ARM_MACH_S3C64XX_COMMON_H, s3c6410_map_io, s3c6410_init

## Control Flow
There is no runtime logic in the header itself. Its flow effect comes from callers including it, then invoking declarations such as s3c6410_init, s3c6410_init_irq, s3c6410_map_io, s3c64xx_dma0_plat_data, s3c64xx_dma1_plat_data or expanding its macros at compile time.

## Dependencies
- include dependencies: <linux/reboot.h>

## Integration Points
- included by peer machine files that call or implement: s3c6410_init, s3c6410_init_irq, s3c6410_map_io, s3c64xx_dma0_plat_data, s3c64xx_dma1_plat_data, s3c64xx_set_timer_source, s3c64xx_timer_init

## Risks
- These definitions are widely reused by platform code, so an apparently local macro or declaration change can silently skew register addressing, IRQ numbering, or callback contracts across many call sites.
- IRQ constants and wake-source masks are tightly coupled to silicon manuals; off-by-one mistakes tend to fail silently until real hardware interrupt traffic arrives.

## Test/Build Signals
- This file is validated indirectly when dependent translation units compile and when macro users resolve to the expected addresses, IRQs, or declarations.
