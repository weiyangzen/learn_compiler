# Research: sources/linux/arch/mips/sgi-ip30/ip30-setup.c

## Purpose
Provides machine-specific support code for the sgi-ip30 platform. The implementation is organized around entry points like `ip30_mem_init`, `ip30_cpu_time_init`, `ip30_per_cpu_init`, `plat_mem_setup`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `ip30_mem_init`, `ip30_cpu_time_init`, `ip30_per_cpu_init`, `plat_mem_setup`. important local structures include `ip30_heart_regs`. notable register or flag macros include `IP30_MAX_PROM_MEMORY`, `IP30_MEMORY_BASE`, `IP30_REAL_MEMORY_START`, `MEM_SHIFT`.

## Control Flow
Generic MIPS hook functions present here include `plat_mem_setup`. The file is mostly platform glue: early hooks initialize local state and later callbacks are invoked by the generic kernel subsystems that own the surrounding workflow.

## Dependencies
Direct dependencies include `linux/init.h`, `linux/io.h`, `linux/kernel.h`, `linux/types.h`, `linux/percpu.h`, `linux/memblock.h`, `asm/bootinfo.h`, `asm/smp-ops.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because the generic architecture reaches it through hooks such as `plat_mem_setup`.

## Risks
The main risk is subtle platform drift: the file may still compile while its hooks no longer match surrounding hardware or generic subsystem expectations.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/init.h`, `linux/io.h`, `linux/kernel.h`, `linux/types.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
