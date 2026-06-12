# Research: sources/linux/drivers/irqchip/irq-gic-v3-mbi.c

## Purpose

This file implements Message Based Interrupt (MBI) support for the ARM GICv3 distributor. MBI is a lightweight MSI-style path where devices signal a GIC SPI by writing to the distributor's `GICD_SETSPI_NSR` register, and for level-capable platform MSI users also write `GICD_CLRSPI_NSR` to clear it. The code is initialized only for device-tree GIC nodes marked as `msi-controller` and carrying `mbi-ranges`.

## Important APIs and Data Structures

- `struct mbi_range` records one allocatable SPI interval: `spi_start`, `nr_spis`, and an allocation bitmap.
- `mbi_init(struct fwnode_handle *fwnode, struct irq_domain *parent)` is the exported init entry used by the GICv3 core after `GICD_TYPER_MBIS` is detected.
- `mbi_irq_chip` is a stacked irqchip that delegates mask, unmask, EOI, type, and affinity operations to the parent GIC domain.
- `mbi_domain_ops` provides MSI parent-domain allocation and free callbacks with `msi_lib_irq_domain_select`.
- `gic_v3_mbi_msi_parent_ops` advertises PCI MSI/MSI-X and platform MSI support, required flags, supported flags, and device-MSI setup.
- `mbi_compose_msi_msg()` and `mbi_compose_mbi_msg()` generate one or two MSI messages targeting `SETSPI_NSR` and optionally `CLRSPI_NSR`.

## Control Flow

Initialization starts in `mbi_init()`. It verifies the DT node has `msi-controller`, parses the `mbi-ranges` property as `(spi_start, nr_spis)` pairs, allocates one bitmap per range, and selects the MBI frame physical base from `mbi-alias` or the GIC register resource. It then calls `mbi_allocate_domain()` to create an MSI parent IRQ domain stacked on the GIC domain.

Allocation flows through `mbi_irq_domain_alloc()`. Under `mbi_lock`, it scans ranges for a power-of-two bitmap region large enough for `nr_irqs`. It prepares the MSI write address through `iommu_dma_prepare_msi()`, allocates corresponding parent GIC SPIs with `mbi_irq_gic_domain_alloc()`, and binds each Linux virq to `mbi_irq_chip` with chip data pointing back to the selected range. Failure unwinds parent allocations and releases the bitmap region.

Freeing flows through `mbi_irq_domain_free()`, which retrieves the range from irq chip data, releases the bitmap region, and frees parent GIC interrupts. Message composition is selected per bus token in `mbi_init_dev_msi_info()`: PCI gets a normal single SETSPI message; platform MSI gets a two-message MBI form and marks the domain/chip as level-MSI capable.

## Dependencies

The file depends on the GICv3 register definitions in `linux/irqchip/arm-gic-v3.h`, generic IRQ domain and MSI infrastructure, `irq-msi-lib` helpers, DT address parsing, bitmap allocation, and `iommu_dma_prepare_msi()`. It assumes an OF firmware node because ACPI has no described MBI support here.

## Integration Points

`irq-gic-v3.c` calls `mbi_init()` when the distributor reports `GICD_TYPER_MBIS`. The resulting MSI parent domain sits below PCI or platform MSI domains and above the wired GIC domain. Devices ultimately receive MSI messages that write to the GIC distributor frame, while normal interrupt state transitions are handled by the parent GIC irqchip.

## Risks

The implementation is DT-only and rejects non-OF parent domains. `mbi-ranges` must be well-formed and match real SPIs; invalid ranges can produce allocation failures or wrong interrupt routing. Allocation uses `get_count_order(nr_irqs)`, so multi-MSI allocations consume aligned power-of-two regions. Error handling after `iommu_dma_prepare_msi()` failure currently returns without releasing the reserved bitmap region, so allocator state can leak on that path. Global state (`mbi_ranges`, `mbi_phys_base`) means this code assumes one MBI provider configuration for the active GIC.

## Test and Build Signals

Relevant build signals are successful compilation with GICv3 MSI support, no missing `irq-msi-lib` or IOMMU DMA symbols, and DT binding coverage for `msi-controller`, `mbi-ranges`, and optional `mbi-alias`. Runtime signals include boot logs for each `MBI range [...]` and `Using MBI frame`, successful PCI MSI/MSI-X and platform MSI allocation, and correct SETSPI/CLRSPI delivery under interrupt load.
