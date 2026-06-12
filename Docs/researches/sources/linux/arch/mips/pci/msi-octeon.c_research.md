# Research: sources/linux/arch/mips/pci/msi-octeon.c

## Purpose
Implements MSI allocation, teardown, interrupt-chip behavior, and initialization for Cavium Octeon PCI/PCIe host controllers.

## Important APIs/Data Structures
Public entry points are `arch_setup_msi_irq`, `arch_teardown_msi_irq`, and `octeon_msi_initialize`. Allocation state lives in `msi_free_irq_bitmask`, `msi_multiple_irq_bitmask`, and `msi_irq_size`, protected by `msi_free_irq_bitmask_lock`. Hardware dispatch uses `msi_rcv_reg`, `mis_ena_reg`, `octeon_irq_chip_msi_pcie`, `octeon_irq_chip_msi_pci`, and four generated interrupt handlers.

## Control Flow
`arch_setup_msi_irq` rejects MSI-X, reads the device MSI capability to determine requested vector count, searches the bitmap for a power-of-two-aligned free block, falls back to a single vector if needed, programs the MSI message address/data based on `octeon_dma_bar_type`, updates the device’s configured queue size, and associates the descriptor with the logical IRQ. `arch_teardown_msi_irq` reverses the bitmap reservation by consulting the contiguous-use mask. Interrupt delivery reads an MSI pending CSR, acknowledges one bit, translates it to a Linux IRQ, and invokes `do_IRQ`. `octeon_msi_initialize` selects PCI vs PCIe CSR banks, installs an IRQ chip/handler for the MSI IRQ range, requests the parent interrupt lines, and sets `msi_irq_size`.

## Dependencies
Depends on generic MSI and IRQ core APIs, Octeon CSR accessors and feature probes, DMA BAR mode globals, and PCI capability access helpers.

## Integration Points
Integrates with the architecture MSI hooks used by generic PCI code, the Octeon interrupt hierarchy, and the CSR layout for different Octeon PCI/PCIe generations. Driver-visible MSI enablement ultimately flows through these arch hooks.

## Risks
Allocation correctness depends on bitmap bookkeeping and alignment rules. The code panics on exhaustion or illegal teardown, which is acceptable for an arch backend but raises the severity of bugs. There is also hardware-mode branching between classic PCI, PCIe, and PCIe2 BAR layouts, so a bad `octeon_dma_bar_type` value breaks every MSI message address.

## Test/Build Signals
Build coverage needs Octeon PCI and MSI configurations. Runtime signals include successful MSI allocation for single- and multi-vector devices, correct teardown, and functioning interrupt delivery on both classic PCI-host and PCIe-host Octeon systems.
