# Research: sources/linux/arch/mips/sgi-ip22/ip22-hpc.c

## Purpose
Maps and publishes the SGI HPC3 and IOC register blocks used by the rest of the platform. The implementation is organized around entry points like `sgihpc_init`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `sgihpc_init`. important local structures include `hpc3_regs`, `sgioc_regs`. exported symbols include `hpc3c0`, `hpc3c1`, `sgioc`.

## Control Flow
The file is mostly platform glue: early hooks initialize local state and later callbacks are invoked by the generic kernel subsystems that own the surrounding workflow.

## Dependencies
Direct dependencies include `linux/export.h`, `linux/init.h`, `linux/types.h`, `asm/io.h`, `asm/sgi/hpc3.h`, `asm/sgi/ioc.h`, `asm/sgi/ip22.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because cross-file linkage is provided by exported symbols `hpc3c0`, `hpc3c1`, `sgioc`.

## Risks
The main risk is subtle platform drift: the file may still compile while its hooks no longer match surrounding hardware or generic subsystem expectations. Exported symbols increase the blast radius because other files may depend on the exact semantics established here.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/export.h`, `linux/init.h`, `linux/types.h`, `asm/io.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
