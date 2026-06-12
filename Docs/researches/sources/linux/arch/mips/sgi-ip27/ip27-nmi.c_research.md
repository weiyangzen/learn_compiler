# Research: sources/linux/arch/mips/sgi-ip27/ip27-nmi.c

## Purpose
Captures and dumps IP27 NMI state across CPUs and nodes for post-mortem diagnostics. The implementation is organized around entry points like `install_cpu_nmi_handler`, `nmi_cpu_eframe_save`, `nmi_dump_hub_irq`, `nmi_node_eframe_save`, which is how this file plugs its machine-specific logic into generic MIPS code.

## Important APIs/Data Structures
Primary routines are `install_cpu_nmi_handler`, `nmi_cpu_eframe_save`, `nmi_dump_hub_irq`, `nmi_node_eframe_save`, `nmi_eframes_save`, `nmi_dump`. notable register or flag macros include `NODE_NUM_CPUS`, `SEND_NMI`.

## Control Flow
Runtime is exception-driven: the file snapshots hardware error state, prints or stores diagnostics, and then hands control back to the trap or panic path.

## Dependencies
Direct dependencies include `linux/kernel.h`, `linux/mmzone.h`, `linux/nodemask.h`, `linux/spinlock.h`, `linux/smp.h`, `linux/atomic.h`, `asm/sn/types.h`, `asm/sn/addrs.h`. Those headers tie the file into generic Linux subsystems such as IRQ, clockevents, memblock, platform devices, reboot, firmware, or SoC registration depending on the local role.

## Integration Points
This file integrates with the rest of the kernel because integration is mostly through the surrounding platform directory and the generic subsystem that invokes this file's callbacks.

## Risks
Error-handling code must preserve diagnostic state while the system is already unstable; bad assumptions can hide the original fault or panic the machine unnecessarily.

## Test/Build Signals
Build-time confidence comes from compiling this file together with includes like `linux/kernel.h`, `linux/mmzone.h`, `linux/nodemask.h`, `linux/spinlock.h`. Runtime evidence depends on booting the target platform and exercising the relevant subsystem path because these files generally have no unit tests.
