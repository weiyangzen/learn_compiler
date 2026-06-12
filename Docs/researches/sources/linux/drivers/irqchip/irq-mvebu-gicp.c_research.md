# Research: sources/linux/drivers/irqchip/irq-mvebu-gicp.c

## Purpose
This driver implements the Marvell AP806 GICP MSI parent controller. It allocates GIC SPI lines from firmware-provided ranges and composes platform MSI messages that write to SETSPI and CLRSPI doorbells.

## Important APIs/Data Structures
`struct mvebu_gicp_spi_range` describes a contiguous SPI range. `struct mvebu_gicp` holds all ranges, total count, allocation bitmap, lock, resource, and device pointer. `gicp_irq_chip` delegates parent operations and provides `gicp_compose_msi_msg()` with two messages for set and clear semantics.

## Control Flow
`mvebu_gicp_probe()` parses `marvell,spi-ranges`, builds the range array and bitmap, finds the parent IRQ domain, optionally maps the doorbell resource to clear pending interrupts 0-63, and creates an MSI parent domain. Allocation picks a free local index, converts it to an SPI with `gicp_idx_to_spi()`, allocates the parent GIC SPI as edge-rising initially, then assigns chip data. Freeing releases the parent and clears the bitmap.

## Dependencies
It depends on OF platform probing, GIC binding constants, platform MSI domain infrastructure, bitmap allocation, `irq-msi-lib`, and parent GIC irqdomains.

## Integration Points
The builtin platform driver matches `"marvell,ap806-gicp"`. It creates a `DOMAIN_BUS_GENERIC_MSI` parent for platform MSI users selected by `MATCH_PLATFORM_MSI`.

## Risks
The clear-on-probe loop assumes 64 clearable slots regardless of configured range count. Range parsing divides the property element count by two, so malformed odd-length data is not explicitly rejected here. Allocation supports only one IRQ per call despite receiving `nr_irqs`.

## Test/Build Signals
Signals include correct SPI range mapping, platform MSI allocation/free, two-message compose output using SETSPI/CLRSPI offsets, and parent GIC SPI allocation with later type delegation.
