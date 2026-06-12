# Research: sources/linux/drivers/irqchip/irq-gic-v5-its.c

## Purpose
This file implements the GICv5 Interrupt Translation Service used as an MSI parent for devices that signal through ITS translate frames. It owns ITS device-table setup, interrupt translation table allocation, EventID allocation, MSI message composition, and OF/ACPI discovery of ITS instances.

## Important APIs/Data Structures
`struct gicv5_its_chip_data` stores the MMIO base, fwnode, device table configuration, MSI domain flags, non-coherency flag, xarray of registered devices, and allocation mutex. `struct gicv5_its_dev` stores a DeviceID, EventID bitmap, ITT configuration, event count, and physical translate-frame address. The key irqchip is `gicv5_its_irq_chip`; the domain operations are `gicv5_its_irq_domain_ops`; MSI lifecycle hooks live in `gicv5_its_msi_domain_ops`.

## Control Flow
Initialization maps the ITS config frame, disables an already-enabled ITS if necessary, programs cacheability/shareability in `ITS_CR1`, allocates a linear or two-level device table, enables the ITS, and creates an MSI parent irqdomain. Device allocation happens from `gicv5_its_msi_prepare()`, which registers the device table entry and allocates an ITT. IRQ allocation reserves EventIDs, prepares IOMMU MSI state, allocates parent LPI IRQs, and records a composed hwirq containing DeviceID and EventID. Activation writes the ITT entry mapping EventID to parent LPI, while deactivation invalidates it and free paths synchronize ITS and IRS state.

## Dependencies
The file depends on GICv5 register definitions and helpers from `arm-gic-v5.h`, MSI parent helpers from `irq-msi-lib.h` and `irq-gic-its-msi-parent.h`, xarrays, bitmaps, IOMMU DMA MSI preparation, OF resource mapping, ACPI MADT and IORT domain token registration. It also depends on `gicv5_global_data.lpi_domain` and GICv5 IRS synchronization helpers supplied by the wider GICv5 driver set.

## Integration Points
`gicv5_its_of_probe()` is called by the GICv5 core for compatible child nodes. `gicv5_its_acpi_probe()` parses GICv5 ITS and translate-frame MADT records and registers IORT domain tokens. The irqdomain it creates is a parent MSI domain layered on top of the GICv5 LPI domain, so device MSI allocation flows through the generic MSI framework and then into LPI allocation in `irq-gic-v5.c`.

## Risks
Two-level table sizing depends on hardware ID registers, `PAGE_SIZE`, and kmalloc limits; wrong sizing can reject devices or waste memory. Non-coherent operation relies on explicit cache maintenance and correct DT/ACPI flags. Fixed-message-data allocations can collide with existing EventIDs. Teardown warns and refuses to unregister a device if its EventID bitmap is not empty, so leaked IRQ allocations can retain ITS device state.

## Test/Build Signals
Build coverage requires GICv5, MSI, ACPI/IORT, and OF configurations. Runtime signals include successful `pr_info()` reporting of the ITS table mode and DeviceID bits, successful MSI allocation for PCI/platform devices, clean LPI activation/deactivation, and absence of cache-sync or table allocation errors during probe.
