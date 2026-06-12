# Research: sources/linux/drivers/irqchip/irq-ls-scfg-msi.c

## Purpose
This file implements Freescale/NXP Layerscape SCFG MSI/MSI-X support. It creates an MSI parent domain, allocates hardware MSI IDs from SCFG MSIR windows, composes MSI messages, and demultiplexes parent GIC interrupts into the MSI domain.

## Important APIs/Data Structures
`struct ls_scfg_msi_cfg` describes variant bit layout. `struct ls_scfg_msir` describes one MSIR register and parent GIC IRQ. `struct ls_scfg_msi` owns registers, MSIIR address, bitmap, MSIR array, lock, and parent MSI domain. `ls_scfg_msi_parent_ops` advertises PCI MSI support through `irq-msi-lib`.

## Control Flow
`ls_scfg_msi_probe()` maps SCFG registers, computes total MSI hwirqs, reserves all bitmap bits, counts parent interrupts, optionally limits them to possible CPUs for affinity mode, initializes each MSIR, then creates the MSI parent domain. Each MSIR setup installs `ls_scfg_msi_irq_handler()` on its GIC IRQ and releases the hwirqs represented by that MSIR. Allocation finds a free bit, prepares IOMMU MSI DMA, and assigns `ls_scfg_msi_parent_chip`. The handler reads the big-endian MSIR register, derives hwirq values from set bits, and forwards them to the domain.

## Dependencies
It depends on platform resources, OF IRQ counting, PCI MSI infrastructure, IOMMU DMA MSI preparation, chained IRQ handlers, and the shared MSI helper library.

## Integration Points
The module platform driver matches several Layerscape compatibles, including legacy misspellings. The early parameter `lsmsi=no-affinity` disables CPU-affinity encoding in MSI data. It provides a PCI MSI parent selected through `DOMAIN_BUS_NEXUS`.

## Risks
`msi_affinity_flag` is global, so one controller can affect all instances. `ls_scfg_msi_setup_hwirq()` return values are ignored in the probe loop, risking partially initialized MSIR arrays. Affinity mode requires enough MSIR parent interrupts for CPUs.

## Test/Build Signals
Signals include MSI/MSI-X allocation, IOMMU MSI preparation success, parent chained IRQ delivery, CPU-affinity message data changes, early parameter behavior, and clean remove restoring chained handlers and removing the domain.
