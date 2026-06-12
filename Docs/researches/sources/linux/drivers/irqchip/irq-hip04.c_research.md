# Research: sources/linux/drivers/irqchip/irq-hip04.c

## Purpose
This file implements the HiSilicon HiP04 interrupt controller, a GIC-like distributor plus per-CPU interface controller with local IRQs and global IRQs.

## Important APIs/Data Structures
`struct hip04_irq_data` stores distributor base, CPU-interface base, domain, and IRQ count. `hip04_cpu_map[]` maps logical CPUs to hardware CPU interface masks. `hip04_irq_chip` provides mask, unmask, EOI, type, SMP affinity, and IPI send callbacks.

## Control Flow
OF init maps distributor and CPU bases, initializes the CPU map, reads the supported IRQ count capped at 510, creates a legacy irqdomain, installs SMP IPI range, registers the top-level handler, initializes distributor state, and registers CPU hotplug initialization. The IRQ handler reads the CPU interface acknowledge register and dispatches valid IRQs through the domain. Domain mapping selects percpu handling for hwirqs below 32 and fasteoi handling for global interrupts.

## Dependencies
The driver depends on ARM GIC register definitions and common configuration helpers, ARM exception/SMP APIs, OF address/IRQ parsing, cpuhotplug, and irqdomain.

## Integration Points
`IRQCHIP_DECLARE(hip04_intc, "hisilicon,hip04-intc", ...)` registers the DT entry. SMP support integrates with `set_smp_ipi_range()` and CPU hotplug. Interrupt consumers use a GIC-like OF specifier translated by `hip04_irq_domain_xlate()`.

## Risks
The CPU interface mask must be discoverable from distributor target registers; failure is critical for SMP boot. Type programming permits limited SPI types and treats PPI misconfiguration as non-fatal. The top-level handler loops until a value above the supported range appears, so spurious signaling behavior must match the expected CPU interface semantics.

## Test/Build Signals
Build coverage requires ARM, OF, SMP paths, and GIC common helpers. Runtime signals include successful IRQ descriptor allocation, correct CPU hotplug initialization, working IPIs, valid affinity targeting, and no critical "GIC CPU mask not found" message.
