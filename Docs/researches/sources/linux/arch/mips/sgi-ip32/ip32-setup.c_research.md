# Research: sources/linux/arch/mips/sgi-ip32/ip32-setup.c

## Purpose
Provides machine-specific support code for the sgi-ip32 platform. The implementation is organized around entry points like `str2hexnum`, `str2eaddr`, `plat_time_init`, `plat_mem_setup`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `str2hexnum`, `str2eaddr`, `plat_time_init`, `plat_mem_setup`. notable register or flag macros include `WAIT_MS`.

## Control Flow
Generic MIPS hook functions present here include `plat_time_init`, `plat_mem_setup`. The file is mostly platform glue: early hooks initialize local state and later callbacks are invoked by the generic kernel subsystems that own the surrounding workflow.

## Dependencies
Direct dependencies include `linux/console.h`, `linux/init.h`, `linux/interrupt.h`, `linux/param.h`, `linux/sched.h`, `linux/string.h`, `asm/bootinfo.h`, `asm/mipsregs.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because the generic architecture reaches it through hooks such as `plat_time_init`, `plat_mem_setup`.

## Risks
The main risk is subtle platform drift: the file may still compile while its hooks no longer match surrounding hardware or generic subsystem expectations.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/console.h`, `linux/init.h`, `linux/interrupt.h`, `linux/param.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
