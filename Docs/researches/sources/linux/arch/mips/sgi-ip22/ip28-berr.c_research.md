# Research: sources/linux/arch/mips/sgi-ip22/ip28-berr.c

## Purpose
Provides the more detailed IP28 bus-error diagnostics and recovery checks for SGI systems. The implementation is organized around entry points like `save_cache_tags`, `save_and_clear_buserr`, `print_cache_tags`, `print_buserr`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `save_cache_tags`, `save_and_clear_buserr`, `print_cache_tags`, `print_buserr`, `check_microtlb`, `check_vdma_memaddr`, `check_vdma_gioaddr`, `ip28_be_interrupt`. important local structures include `hpc3_stat`. notable register or flag macros include `tag`, `GIO_ERRMASK`, `CPU_ERRMASK`.

## Control Flow
Runtime is exception-driven: the file snapshots hardware error state, prints or stores diagnostics, and then hands control back to the trap or panic path.

## Dependencies
Direct dependencies include `linux/init.h`, `linux/kernel.h`, `linux/mm.h`, `linux/sched.h`, `linux/sched/debug.h`, `linux/sched/signal.h`, `linux/seq_file.h`, `asm/addrspace.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because integration is mostly through the surrounding platform directory and the generic subsystem that invokes this file's callbacks.

## Risks
Error-handling code must preserve diagnostic state while the system is already unstable; bad assumptions can hide the original fault or panic the machine unnecessarily.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/init.h`, `linux/kernel.h`, `linux/mm.h`, `linux/sched.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
