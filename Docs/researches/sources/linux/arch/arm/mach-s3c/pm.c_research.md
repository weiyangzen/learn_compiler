# Research: sources/linux/arch/arm/mach-s3c/pm.c

## Purpose
for external use.

## Important APIs/Data Structures
- functions: s3c_irqext_wake, s3c_pm_enter, s3c_pm_prepare, s3c_pm_finish, s3c_pm_init
- macros/constants: any_allowed

## Control Flow
The main callable path is organized around s3c_irqext_wake, s3c_pm_enter, s3c_pm_prepare, s3c_pm_finish, s3c_pm_init. The suspend path saves machine state, programs wake sources, hands control to `cpu_suspend()`, and restores register blocks and UART state on resume.

## Dependencies
- include dependencies: <linux/init.h>, <linux/suspend.h>, <linux/errno.h>, <linux/delay.h>, <linux/of.h>, <linux/serial_s3c.h>, <linux/io.h>, <asm/cacheflush.h>, <asm/suspend.h>, "map.h", "regs-clock.h", "regs-irq.h"
- depends on Linux suspend, syscore, and CPU-resume infrastructure

## Integration Points
- installs platform suspend callbacks into the generic PM core

## Risks
- This translation unit touches low-level board or SoC state, so wrong register values, GPIO polarity, or callback ordering can break boot, suspend, or peripheral bring-up in ways that are hard to recover from remotely.
- IRQ constants and wake-source masks are tightly coupled to silicon manuals; off-by-one mistakes tend to fail silently until real hardware interrupt traffic arrives.

## Test/Build Signals
- The clearest runtime signal is successful suspend/resume with wake events, UART recovery, and wake-status logging behaving as expected.
