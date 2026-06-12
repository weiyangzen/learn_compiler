# Research: sources/linux/arch/arm/mach-s3c/pm-s3c64xx.c

## Purpose
Not all domains provide power status readback.

## Important APIs/Data Structures
- functions: s3c64xx_pd_off, s3c64xx_pd_on, s3c_pm_configure_extint, s3c_pm_restore_core, s3c_pm_save_core, s3c64xx_cpu_suspend, s3c64xx_pm_prepare, s3c64xx_pm_init
- data structures: s3c64xx_pm_domain, generic_pm_domain, sleep_save
- static tables/arrays: core_save, misc_save, wake_irqs

## Control Flow
The main callable path is organized around s3c64xx_pd_off, s3c64xx_pd_on, s3c_pm_configure_extint, s3c_pm_restore_core, s3c_pm_save_core. Registration hooks such as s3c64xx_pm_initcall connect the file into kernel init or machine-description dispatch. Most state transitions are explicit MMIO read/modify/write sequences over controller registers rather than indirect helper APIs.

## Dependencies
- include dependencies: <linux/init.h>, <linux/suspend.h>, <linux/serial_core.h>, <linux/io.h>, <linux/gpio.h>, <linux/pm_domain.h>, "map.h", "irqs.h", "cpu.h", "devs.h", "pm.h", "wakeup-mask.h"
- relies on Linux MMIO accessors and SoC virtual/physical address macros

## Integration Points
- init or machine hooks: s3c64xx_pm_initcall

## Risks
- This translation unit touches low-level board or SoC state, so wrong register values, GPIO polarity, or callback ordering can break boot, suspend, or peripheral bring-up in ways that are hard to recover from remotely.
- Register save/restore order matters; mismatched sequencing can leave clocks, wake masks, or interrupt controllers in a partially restored state.
- IRQ constants and wake-source masks are tightly coupled to silicon manuals; off-by-one mistakes tend to fail silently until real hardware interrupt traffic arrives.

## Test/Build Signals
- Basic build coverage is that `pm-s3c64xx.c` compiles and links with callers of s3c64xx_pd_off, s3c64xx_pd_on, s3c_pm_configure_extint, s3c_pm_restore_core.
