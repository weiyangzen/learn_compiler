# Research: sources/linux/drivers/irqchip/irq-bcm2712-mip.c

## Purpose
`irq-bcm2712-mip.c` implements the Broadcom BCM2712 MIP MSI-X interrupt controller. It creates an MSI parent domain backed by a bitmap allocator and translates MSI allocations into edge-triggered parent GIC interrupts.

## Important APIs/Data Structures
- `struct mip_priv` stores MMIO base, MSI message address, range metadata, allocation bitmap, parent domain, and device.
- `mip_compose_msi_msg()` writes the MSI address and hwirq data.
- `mip_middle_domain_alloc()` allocates hwirqs and parent interrupts.
- `mip_msi_parent_ops` describes supported MSI/MSI-X flags to the MSI core.

## Control Flow
Probe allocates private state, parses `brcm,msi-offset`, `msi-ranges`, and the second `reg` entry for the MSI write address, maps registers, allocates a bitmap, and calls `mip_init_domains()`. Allocation reserves a contiguous power-of-two bitmap region, builds a GIC fwspec, allocates parent IRQs, marks parent lines edge-rising, and sets the MIP chip on the middle domain. Freeing reverses parent allocation and bitmap reservation.

## Dependencies
The driver depends on platform irqchip probing, OF MSI range parsing, parent irq domains, `irq-msi-lib`, MSI parent domains, and bitmap region allocation.

## Integration Points
The `brcm,bcm2712-mip` platform irqchip match registers a generic MSI domain for PCI MSI/MSI-X users routed through the parent GIC.

## Risks
MSI range parsing is strict and missing parent domains fail probe. Bitmap allocation uses `ilog2(nr_irqs)`, so non-power-of-two allocation assumptions would break. The free path depends on hwirq offsets matching allocation math.

## Test/Build Signals
Build with BCM2712, MSI, and irqchip platform driver support. Runtime signals include the debug line showing count/base/offset/address, successful PCI MSI-X allocation, and edge-rising parent IRQs.
