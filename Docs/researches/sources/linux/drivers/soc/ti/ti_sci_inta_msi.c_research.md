# Research: sources/linux/drivers/soc/ti/ti_sci_inta_msi.c

## Purpose
Provides a TI-SCI Interrupt Aggregator MSI helper layer that creates MSI IRQ domains and allocates MSI descriptors from TI-SCI resource ranges for K3 devices.

## Important APIs/Data Structures
Exported APIs are `ti_sci_inta_msi_create_irq_domain` and `ti_sci_inta_msi_domain_alloc_irqs`. The file uses `struct msi_domain_info`, `struct irq_chip`, `struct ti_sci_resource`, `struct msi_desc`, and platform-device IDs as allocation context.

## Control Flow
Domain creation patches the supplied MSI irq chip to delegate resource, mask, unmask, ack, and type operations to the parent domain, installs no-op compose/write callbacks, sets `MSI_FLAG_FREE_MSI_DESCS`, creates the MSI domain, and marks it with `DOMAIN_BUS_TI_SCI_INTA_MSI`. IRQ allocation sets up per-device MSI data, inserts one MSI descriptor per primary and secondary TI-SCI resource index, then allocates all descriptors from the default MSI domain while holding the descriptor lock.

## Dependencies
Depends on Linux MSI core, irqdomain, platform devices, TI-SCI resource descriptors, and the public TI-SCI INTA MSI header. Device users must have a valid `pdev->id`.

## Integration Points
K3 ringacc uses this file to allocate MSI vectors for ring IDs discovered from TI-SCI resource ranges. Parent interrupt controllers provide the actual IRQ chip behavior through parent-domain delegation.

## Risks
Descriptor insertion is all-or-nothing; any failure frees all MSI descriptors. The allocation path uses `msi_domain_alloc_irqs_all_locked` because resource ranges may contain gaps, so clients must map by MSI index rather than assuming compact Linux IRQ ordering. No-op MSI message functions rely on firmware/parent domain semantics rather than normal PCI-style message writes.

## Test/Build Signals
Build with TI-SCI protocol, MSI, and irqdomain support. Runtime checks include creation of a domain with bus token `DOMAIN_BUS_TI_SCI_INTA_MSI`, successful descriptor allocation for all resource ranges, and downstream clients resolving positive Linux IRQs with `msi_get_virq`.
