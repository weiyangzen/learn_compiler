# Research: sources/linux/arch/mips/sibyte/common/bus_watcher.c

## Purpose
Handles SiByte bus-watcher interrupts and publishes decoded statistics through procfs. The implementation is organized around entry points like `print_summary`, `check_bus_watcher`, `bw_proc_show`, `create_proc_decoder`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `print_summary`, `check_bus_watcher`, `bw_proc_show`, `create_proc_decoder`, `sibyte_bw_int`, `sibyte_bus_watcher`. important local structures include `bw_stats_struct`.

## Control Flow
Entry into the file is visible through init hooks such as `device_initcall(sibyte_bus_watcher)`. Runtime is exception-driven: the file snapshots hardware error state, prints or stores diagnostics, and then hands control back to the trap or panic path.

## Dependencies
Direct dependencies include `linux/init.h`, `linux/kernel.h`, `linux/interrupt.h`, `linux/sched.h`, `linux/proc_fs.h`, `linux/seq_file.h`, `asm/io.h`, `asm/sibyte/sb1250.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because Boot integration is explicit through `device_initcall(sibyte_bus_watcher)`.

## Risks
Error-handling code must preserve diagnostic state while the system is already unstable; bad assumptions can hide the original fault or panic the machine unnecessarily.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/init.h`, `linux/kernel.h`, `linux/interrupt.h`, `linux/sched.h`, plus init-hook registration through `device_initcall(sibyte_bus_watcher)`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
