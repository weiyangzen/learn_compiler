# Research: sources/linux/arch/mips/sgi-ip27/ip27-init.c

## Purpose
Bootstraps the SGI IP27 platform, per-hub/per-CPU state, and early PROM memory flow. The implementation is organized around entry points like `per_hub_init`, `per_cpu_init`, `plat_mem_setup`, `prom_init`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `per_hub_init`, `per_cpu_init`, `plat_mem_setup`, `prom_init`. important local structures include `cpuinfo_ip27`. exported symbols include `sn_cpu_info`. notable register or flag macros include `CPU_NONE`.

## Control Flow
Generic MIPS hook functions present here include `plat_mem_setup`, `prom_init`. The file is mostly platform glue: early hooks initialize local state and later callbacks are invoked by the generic kernel subsystems that own the surrounding workflow.

## Dependencies
Direct dependencies include `linux/kernel.h`, `linux/init.h`, `linux/sched.h`, `linux/smp.h`, `linux/mm.h`, `linux/export.h`, `linux/cpumask.h`, `asm/bootinfo.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because cross-file linkage is provided by exported symbols `sn_cpu_info`; the generic architecture reaches it through hooks such as `plat_mem_setup`, `prom_init`.

## Risks
The main risk is subtle platform drift: the file may still compile while its hooks no longer match surrounding hardware or generic subsystem expectations. Exported symbols increase the blast radius because other files may depend on the exact semantics established here.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/kernel.h`, `linux/init.h`, `linux/sched.h`, `linux/smp.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
