# Research: sources/linux/drivers/dma/amd/ae4dma/ae4dma-pci.c

## Purpose
`ae4dma-pci.c` is the PCI transport and device-lifetime layer for AE4DMA. It discovers the device, maps BARs, chooses IRQ mode, and hands control to the AE4 core.

## Important APIs/Data Structures
- IRQ helpers:
  - `ae4_get_irqs()`
  - `ae4_free_irqs()`
- Lifecycle:
  - `ae4_pci_probe()`
  - `ae4_pci_remove()`
  - `ae4_deinit()`
- Tables:
  - `ae4_pci_table`
  - `ae4_pci_driver`

## Control Flow
- Probe allocates `struct ae4_device` and MSI-X bookkeeping, enables the PCI device, maps memory BARs using `pcim_iomap_regions()`, selects the MMIO base, acquires MSI-X vectors or falls back to MSI, sets bus mastering and a 48-bit DMA mask, stores driver data, then calls `ae4_core_init()`.
- IRQ setup prefers one MSI-X vector per potential hardware queue and otherwise replicates a single MSI vector across queue slots.
- Remove destroys AE4 workqueues and frees IRQ vectors.

## Dependencies
- PCI managed resource APIs.
- AE4 core logic in `ae4dma-dev.c`.
- PTDMA-derived device structure embedded in `struct ae4_device`.

## Integration Points
- Device ID `0x149B` binds the AE4DMA PCI driver.
- The file is conditionally linked into `ae4dma.o` under `CONFIG_PCI`.

## Risks
- The MSI-X allocation path uses the current loop counter value as both min and max vector count, so correctness depends on `ARRAY_SIZE(msix_entry)` setup and the final `v` value.
- Probe error handling only calls `ae4_deinit()`, so core init must be safe under partial initialization failures.
- The code sets the DMA mask without checking the return value.

## Test/Build Signals
- `MODULE_DEVICE_TABLE(pci, ae4_pci_table)` enables modalias binding.
- Successful runtime probe requires BAR mapping, IRQ provisioning, and `ae4_core_init()` success.
