# Research: sources/linux/arch/mips/sgi-ip22/ip22-berr.c

## Purpose
Captures and reports SGI IP22 bus errors and wires a machine-specific bus-error handler. The implementation is organized around entry points like `save_and_clear_buserr`, `print_buserr`, `ip22_be_interrupt`, `ip22_be_handler`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `save_and_clear_buserr`, `print_buserr`, `ip22_be_interrupt`, `ip22_be_handler`, `ip22_be_init`. notable register or flag macros include `GIO_ERRMASK`, `CPU_ERRMASK`.

## Control Flow
Runtime is exception-driven: the file snapshots hardware error state, prints or stores diagnostics, and then hands control back to the trap or panic path.

## Dependencies
Direct dependencies include `linux/init.h`, `linux/kernel.h`, `linux/sched/signal.h`, `asm/addrspace.h`, `asm/traps.h`, `asm/branch.h`, `asm/irq_regs.h`, `asm/sgi/mc.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because integration is mostly through the surrounding platform directory and the generic subsystem that invokes this file's callbacks.

## Risks
Error-handling code must preserve diagnostic state while the system is already unstable; bad assumptions can hide the original fault or panic the machine unnecessarily.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/init.h`, `linux/kernel.h`, `linux/sched/signal.h`, `asm/addrspace.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
