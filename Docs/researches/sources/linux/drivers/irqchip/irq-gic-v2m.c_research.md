# Research: sources/linux/drivers/irqchip/irq-gic-v2m.c

## Purpose
`irq-gic-v2m.c` implements ARM GICv2m MSI/MSI-X frame support. It discovers MSI frames from DT or ACPI, allocates SPI ranges as MSI vectors, composes MSI messages, and creates an MSI parent irq domain above the GIC parent.

## Important APIs/Data Structures
- `struct v2m_data` describes one MSI frame, including resource, SPI range, bitmap, flags, and fwnode.
- `v2m_nodes` stores all discovered frames.
- `gicv2m_irq_domain_alloc()` reserves aligned SPI regions and allocates parent GIC IRQs.
- `gicv2m_compose_msi_msg()` builds address/data payloads, including quirks.
- `gicv2m_msi_parent_ops` defines MSI core capabilities.

## Control Flow
DT init scans `arm,gic-v2m-frame` children marked `msi-controller`; ACPI init parses MADT MSI frame entries. Each frame maps MMIO, reads or overrides MSI_TYPER values, validates the SPI range, applies implementation quirks, allocates a bitmap, and joins `v2m_nodes`. Domain creation uses the first frame fwnode and parent GIC domain. MSI allocation finds a free aligned region in any frame, prepares IOMMU MSI addressing, allocates edge-rising parent GIC IRQs, and installs the v2m chip.

## Dependencies
The driver depends on OF or ACPI firmware discovery, GIC parent irq domains, MSI parent domains, PCI/platform MSI support, IOMMU DMA MSI preparation, bitmap allocation, and ARM GIC definitions.

## Integration Points
`gicv2m_init()` is called by the GICv2 driver with the parent fwnode/domain. It supports PCI MSI/MSI-X and platform MSI through `irq-msi-lib`.

## Risks
SPI range validation is strict. X-Gene, Broadcom NS2, and Amazon Graviton quirks alter MSI data/address behavior. On IOMMU MSI preparation failure, the allocated bitmap region is not released before returning in the current allocation path.

## Test/Build Signals
Runtime signals include `range... SPI[...]` logs, successful MSI parent domain creation, PCI MSI allocation, correct message address/data values, and teardown on init failure.
