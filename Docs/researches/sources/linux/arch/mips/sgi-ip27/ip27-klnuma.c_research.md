# Research: sources/linux/arch/mips/sgi-ip27/ip27-klnuma.c

## Purpose
Implements IP27 NUMA text-replication helpers and node-local free-memory discovery. The implementation is organized around entry points like `setup_replication_mask`, `set_ktext_source`, `copy_kernel`, `replicate_kernel_text`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `setup_replication_mask`, `set_ktext_source`, `copy_kernel`, `replicate_kernel_text`, `node_getfirstfree`.

## Control Flow
The file is mostly platform glue: early hooks initialize local state and later callbacks are invoked by the generic kernel subsystems that own the surrounding workflow.

## Dependencies
Direct dependencies include `linux/init.h`, `linux/mm.h`, `linux/mmzone.h`, `linux/kernel.h`, `linux/nodemask.h`, `linux/string.h`, `asm/page.h`, `asm/sections.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because integration is mostly through the surrounding platform directory and the generic subsystem that invokes this file's callbacks.

## Risks
The main risk is subtle platform drift: the file may still compile while its hooks no longer match surrounding hardware or generic subsystem expectations.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/init.h`, `linux/mm.h`, `linux/mmzone.h`, `linux/kernel.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
