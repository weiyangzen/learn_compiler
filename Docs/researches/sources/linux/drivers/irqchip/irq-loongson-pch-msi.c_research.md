# Research: sources/linux/drivers/irqchip/irq-loongson-pch-msi.c

## Purpose
This file implements Loongson PCH MSI support. It creates a PCI MSI parent domain backed by a bitmap of PCH vector numbers and composes MSI messages using a configured doorbell address and hwirq data payload.

## Important APIs/Data Structures
`struct pch_msi_data` contains a mutex-protected bitmap, the doorbell physical address, vector base, and vector count. `middle_irq_chip` delegates mask, unmask, ack, and affinity to the parent and supplies `pch_msi_compose_msi_msg()`. `pch_msi_parent_ops` describes PCI MSI/MSI-X capabilities and uses shared helpers from `irq-msi-lib`.

## Control Flow
`pch_msi_init()` allocates controller state, initializes the bitmap, and calls `pch_msi_init_domains()` to create an MSI parent domain over the PCH interrupt parent. Allocation finds a free power-of-two bitmap region sized by `nr_irqs`, allocates matching parent interrupts, and assigns hwirq/chip data to each virtual IRQ. Freeing releases parent IRQs and the bitmap region. OF setup parses `loongson,msi-base-vec`, `loongson,msi-num-vecs`, and the doorbell resource. ACPI setup uses MADT MSI PIC data or, in AVEC mode, marks an existing parent domain as MSI-capable.

## Dependencies
It depends on PCI MSI infrastructure, `msi_create_parent_irq_domain()`, bitmap allocation helpers, OF PCI parsing, ACPI Loongson structures, and `irq-msi-lib`.

## Integration Points
OF registration uses `"loongson,pch-msi-1.0"`. `get_pch_msi_handle()` exposes the correct fwnode for ACPI PCI segments, falling back to the first domain or AVEC parent.

## Risks
`nr_pics` and handle storage are global and bounded by `MAX_IO_PICS` without an explicit overflow check. Bitmap allocation uses `get_count_order()`, so multi-MSI requests consume aligned power-of-two regions. Parent allocation failure paths must keep bitmap state synchronized.

## Test/Build Signals
Signals include PCI MSI domain selection, MSI-X and multi-MSI allocation/free cycles, correct doorbell/data messages, ACPI segment lookup, and AVEC mode updating parent domain MSI flags.
