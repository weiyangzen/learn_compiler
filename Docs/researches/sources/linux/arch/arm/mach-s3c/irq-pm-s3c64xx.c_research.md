# Research: sources/linux/arch/arm/mach-s3c/irq-pm-s3c64xx.c

## Purpose
NOTE: Code in this file is not used when booting with Device Tree support.

## Important APIs/Data Structures
- functions: s3c64xx_irq_pm_suspend, s3c64xx_irq_pm_resume, s3c64xx_syscore_init
- data structures: sleep_save, irq_grp_save, syscore
- static tables/arrays: irq_save
- macros/constants: SERIAL_SAMSUNG_UARTS

## Control Flow
The main callable path is organized around s3c64xx_irq_pm_suspend, s3c64xx_irq_pm_resume, s3c64xx_syscore_init. Registration hooks such as s3c64xx_syscore_init connect the file into kernel init or machine-description dispatch. Most state transitions are explicit MMIO read/modify/write sequences over controller registers rather than indirect helper APIs.

## Dependencies
- include dependencies: <linux/kernel.h>, <linux/syscore_ops.h>, <linux/interrupt.h>, <linux/serial_core.h>, <linux/serial_s3c.h>, <linux/irq.h>, <linux/io.h>, <linux/of.h>, "map.h", "regs-gpio.h", "cpu.h", "pm.h"
- relies on Linux MMIO accessors and SoC virtual/physical address macros
- depends on Linux suspend, syscore, and CPU-resume infrastructure

## Integration Points
- init or machine hooks: s3c64xx_syscore_init
- integrates with syscore save/restore ordering for late suspend or early resume

## Risks
- This translation unit touches low-level board or SoC state, so wrong register values, GPIO polarity, or callback ordering can break boot, suspend, or peripheral bring-up in ways that are hard to recover from remotely.
- Register save/restore order matters; mismatched sequencing can leave clocks, wake masks, or interrupt controllers in a partially restored state.
- IRQ constants and wake-source masks are tightly coupled to silicon manuals; off-by-one mistakes tend to fail silently until real hardware interrupt traffic arrives.

## Test/Build Signals
- Basic build coverage is that `irq-pm-s3c64xx.c` compiles and links with callers of s3c64xx_irq_pm_suspend, s3c64xx_irq_pm_resume, s3c64xx_syscore_init.
