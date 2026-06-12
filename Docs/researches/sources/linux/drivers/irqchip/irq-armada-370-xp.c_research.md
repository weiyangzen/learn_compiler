# Research: sources/linux/drivers/irqchip/irq-armada-370-xp.c

## Purpose
This file implements the Marvell Armada 370/XP MPIC interrupt controller, including global IRQs, per-CPU interrupts, IPIs, PCI MSI doorbells, CPU hotplug, and suspend/resume handling.

## Important APIs/data structures
Primary state is `struct mpic`, with global `mpic_data`. Important routines include `mpic_irq_mask()`, `mpic_irq_unmask()`, `mpic_set_affinity()`, `mpic_irq_map()`, `mpic_handle_irq()`, `mpic_handle_cascade_irq()`, `mpic_ipi_init()`, `mpic_ipi_send_mask()`, `mpic_msi_init()`, `mpic_msi_alloc()`, `mpic_compose_msi_msg()`, `mpic_starting_cpu()`, `mpic_suspend()`, `mpic_resume()`, and `mpic_of_init()`.

## Control flow
OF init maps global and per-CPU MPIC regions, determines interrupt counts, creates the primary irqdomain, initializes MSI and IPI domains when available, installs the root or cascaded IRQ handler, and registers CPU hotplug/syscore hooks. At runtime the handler acknowledges pending hwirqs, dispatches normal interrupts, and separately handles doorbell-based MSI/IPI sources. Mask/unmask and affinity routines program source control and CPU masks.

## Dependencies
The file depends on bitfield helpers, IRQ domains, chained IRQs, MSI library, PCI/OF PCI support, CPU hotplug, syscore operations, ARM exception/SMP helpers, MMIO, and optional PCI MSI support.

## Integration points
`IRQCHIP_DECLARE(marvell_mpic, "marvell,mpic", mpic_of_init)` provides DT initialization. The driver integrates with Linux generic IRQ domains, PCI MSI domains, SMP IPI mechanisms, CPU hotplug callbacks, and system suspend/resume.

## Risks
Doorbell partitioning between IPIs and PCI MSI must match hardware capability. Per-CPU register programming during hotplug/resume is fragile. Affinity masks are limited by MPIC CPU targeting bits. Cascaded and root-handler modes follow different dispatch paths.

## Test/build signals
Build is controlled by `CONFIG_ARMADA_370_XP_IRQ`. Runtime signals include boot interrupt delivery, MSI interrupts from PCI devices when enabled, SMP IPIs, CPU hotplug reinitialization, and preserved interrupt masks across suspend/resume.
