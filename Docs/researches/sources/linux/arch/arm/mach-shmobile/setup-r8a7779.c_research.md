# Research: sources/linux/arch/arm/mach-shmobile/setup-r8a7779.c

## Purpose
This file defines the DT machine descriptor for R8A7779 and performs its SoC-specific interrupt-routing setup. It also attaches the R8A7779 SMP backend to the machine descriptor.

## Important APIs/Data Structures
The main logic is `r8a7779_init_irq_dt()`, which programs `INT2NTSR0/1` and `INT2SMSKCR0-4` after `irqchip_init()`. The `DT_MACHINE_START(R8A7779_DT, ...)` descriptor sets `.smp = smp_ops(r8a7779_smp_ops)`, `.init_irq = r8a7779_init_irq_dt`, and `.init_late = shmobile_init_late`.

## Control Flow
When DT matching selects this machine, IRQ setup maps the HPB block, initializes generic irqchips, routes interrupt notifications to ARM, unmasks all known INTCS2 sources, and unmaps the block. SMP preparation then follows the operations object from `smp-r8a7779.c`.

## Dependencies
It depends on fixed HPB interrupt-controller register offsets, ARM irqchip support, and the SMP operations declaration from `r8a7779.h`. The file is tightly coupled to R8A7779 interrupt topology.

## Integration Points
It connects the SoC-specific IRQ routing to the shared Renesas suspend and SMP infrastructure. In this subset it is the descriptor-level entry point that makes `smp-r8a7779.c` active on matching DTs.

## Risks
Like the R8A7778 setup, the hard-coded route and mask values are sensitive and easy to get wrong. Because the descriptor also enables SMP, interrupt misconfiguration can compound with multicore bring-up failures.

## Test/Build Signals
Build signals include successful linkage with `smp-r8a7779.c`. Runtime validation includes correct IRQ delivery plus working secondary CPU power-up and hotplug on R8A7779.
