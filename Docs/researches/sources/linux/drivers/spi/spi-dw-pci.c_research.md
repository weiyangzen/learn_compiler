# Research: sources/linux/drivers/spi/spi-dw-pci.c

## Purpose
`spi-dw-pci.c` is the PCI glue driver for DesignWare SPI controllers. It binds known Intel PCI IDs, maps BAR0, allocates an IRQ vector, fills `struct dw_spi` platform details, enables the appropriate DMA backend, and registers the shared DW SPI controller.

## Important APIs/Data Structures
`struct dw_spi_pci_desc` carries a setup callback, chip-select count, bus number, and maximum frequency for each PCI ID. The MID descriptors call `dw_spi_pci_mid_init()`, which reads the legacy Moorestown/MID clock divider register and enables the Medfield DMA setup. The Elkhart Lake descriptor uses `dw_spi_pci_generic_init()` and a fixed 100 MHz maximum frequency. The core state is stored directly in `struct dw_spi`.

## Control Flow
Probe enables the PCI device with managed PCI helpers, allocates `struct dw_spi`, records BAR physical address, sets the device bus master bit, allocates one IRQ vector, maps BAR0 with `pcim_iomap_region()`, and assigns `dws->irq`. It then applies descriptor data and calls the descriptor setup callback. After `dw_spi_add_controller()` succeeds, the driver stores the same `dw_spi` pointer as PCI driver data and configures runtime PM autosuspend. Remove forbids runtime PM, unregisters the DW controller, and frees IRQ vectors. System suspend and resume delegate to the shared DW SPI core.

## Dependencies
This file depends on PCI, runtime PM, the Linux SPI core, and `spi-dw.h`. MID support also directly maps a fixed clock-control register with `ioremap()` and depends on `dw_spi_dma_setup_mfld()` from the DMA helper when DMA is enabled.

## Integration Points
The PCI ID table covers Intel MID controllers and Elkhart Lake PSE SPI controllers. The driver imports the `"SPI_DW_CORE"` namespace and relies on common DW SPI functions for all protocol-level behavior. Runtime PM is configured locally but actual suspend/resume controller state is handled by the shared core.

## Risks
The MID clock path uses a fixed physical register address and bus-number-based offset, so it is specific to old Intel MID hardware. Descriptor absence is treated as `-ENODEV`, which is appropriate because all IDs should provide data. DMA selection differs between MID and generic PCI devices; using the wrong descriptor would break channel acquisition. The probe path frees IRQ vectors on failures after allocation but relies on managed mapping/allocation for most other resources.

## Test/Build Signals
Build coverage needs PCI and the DW SPI core. Runtime signs include the `"found PCI SPI controller"` info log, successful DMA setup for supported devices, and proper removal without leaked IRQ vectors. Useful tests include probing each listed PCI ID, runtime PM autosuspend/resume, suspend/resume, PIO fallback when DMA is unavailable, and SPI transfers across all native chip-select counts.
