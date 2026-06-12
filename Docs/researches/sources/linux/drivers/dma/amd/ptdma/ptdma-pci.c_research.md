# Research: sources/linux/drivers/dma/amd/ptdma/ptdma-pci.c

## Purpose
`ptdma-pci.c` is the PCI discovery and teardown layer for the classic PTDMA device. It allocates the device object, maps BARs, provisions MSI-X or MSI, sets the DMA mask, and calls into the PTDMA core.

## Important APIs/Data Structures
- `struct pt_msix`
- Helpers:
  - `pt_alloc_struct()`
  - `pt_get_msix_irqs()`
  - `pt_get_msi_irq()`
  - `pt_get_irqs()`
  - `pt_free_irqs()`
- Lifecycle:
  - `pt_pci_probe()`
  - `pt_pci_remove()`
- Static data:
  - `dev_vdata[]`
  - `pt_pci_table`

## Control Flow
- Probe allocates `struct pt_device` plus MSI bookkeeping, pulls transport-specific BAR metadata from the PCI ID table, enables the device, maps BARs, selects the MMIO base from `dev_vdata->bar`, acquires interrupts with MSI-X fallback to MSI, sets bus mastering and a 48-bit or 32-bit DMA mask, stores driver data, and calls `pt_core_init()`.
- Remove calls `pt_core_destroy()` and then disables MSI-X or MSI state.

## Dependencies
- PCI APIs, managed memory allocation, and MMIO mapping.
- PTDMA core initialization from `ptdma-dev.c`.

## Integration Points
- Device ID `0x1498` binds this driver.
- The `driver_data` pointer in the PCI table supplies BAR selection through `struct pt_dev_vdata`.

## Risks
- Probe error handling logs failure but does not explicitly unwind every partially initialized PTDMA resource; it relies on managed resources and the core init path’s own cleanup.
- Only one BAR layout is described in `dev_vdata`, so hardware variation would require extending this table.

## Test/Build Signals
- `MODULE_DEVICE_TABLE(pci, pt_pci_table)` enables autoloading.
- Runtime success depends on IRQ setup plus `pt_core_init()` succeeding after BAR mapping.
