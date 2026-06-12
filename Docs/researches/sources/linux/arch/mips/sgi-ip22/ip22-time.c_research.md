# Research: sources/linux/arch/mips/sgi-ip22/ip22-time.c

## Purpose
Provides IP22 timer calibration and periodic interrupt handling around the 8254-style timer path. The implementation is organized around entry points like `dosample`, `plat_time_init`, `indy_8254timer_irq`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `dosample`, `plat_time_init`, `indy_8254timer_irq`.

## Control Flow
Generic MIPS hook functions present here include `plat_time_init`. The file is mostly platform glue: early hooks initialize local state and later callbacks are invoked by the generic kernel subsystems that own the surrounding workflow.

## Dependencies
Direct dependencies include `linux/bcd.h`, `linux/i8253.h`, `linux/init.h`, `linux/irq.h`, `linux/kernel.h`, `linux/interrupt.h`, `linux/kernel_stat.h`, `linux/time.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because the generic architecture reaches it through hooks such as `plat_time_init`.

## Risks
The main risk is subtle platform drift: the file may still compile while its hooks no longer match surrounding hardware or generic subsystem expectations.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/bcd.h`, `linux/i8253.h`, `linux/init.h`, `linux/irq.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
