# Research: sources/linux/arch/arm/mach-s3c/pm-common.h

## Purpose
Header that centralizes copyright (C) 2013 Samsung Electronics Co., Ltd. Tomasz Figa <t.figa@samsung.com> Copyright (c) 2004 Simtec Electronics http://armlinux.simtec.co.uk.

## Important APIs/Data Structures
- exported declarations: s3c_pm_do_save, s3c_pm_do_restore, s3c_pm_do_restore_core
- data structures: sleep_save
- macros/constants: __PLAT_SAMSUNG_PM_COMMON_H, SAVE_ITEM

## Control Flow
There is no runtime logic in the header itself. Its flow effect comes from callers including it, then invoking declarations such as s3c_pm_do_save, s3c_pm_do_restore, s3c_pm_do_restore_core or expanding its macros at compile time.

## Dependencies
- include dependencies: <linux/irq.h>, <linux/soc/samsung/s3c-pm.h>

## Integration Points
- included by peer machine files that call or implement: s3c_pm_do_save, s3c_pm_do_restore, s3c_pm_do_restore_core

## Risks
- These definitions are widely reused by platform code, so an apparently local macro or declaration change can silently skew register addressing, IRQ numbering, or callback contracts across many call sites.
- IRQ constants and wake-source masks are tightly coupled to silicon manuals; off-by-one mistakes tend to fail silently until real hardware interrupt traffic arrives.

## Test/Build Signals
- This file is validated indirectly when dependent translation units compile and when macro users resolve to the expected addresses, IRQs, or declarations.
