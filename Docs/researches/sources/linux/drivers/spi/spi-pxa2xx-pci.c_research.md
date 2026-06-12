# Research: sources/linux/drivers/spi/spi-pxa2xx-pci.c

## Purpose

This file is PCI glue for PXA2xx-compatible SSP SPI controllers found in Intel CE4100, Quark X1000, Bay Trail, Braswell, Merrifield, and Lynx Point devices. It discovers PCI resources, creates platform/controller data, registers a fixed-rate SSP clock, wires DMA filter parameters where available, and invokes the shared PXA2xx SPI core.

## Important APIs/data structures

- `struct pxa_spi_info` contains a setup function selected by PCI ID.
- Static `struct dw_dma_slave` objects encode DesignWare DMA request IDs for LPSS, Merrifield, Braswell, and Lynx Point variants.
- Setup helpers `lpss_spi_setup()`, `ce4100_spi_setup()`, `mrfld_spi_setup()`, and `qrk_spi_setup()` populate `struct pxa2xx_spi_controller`.
- `pxa2xx_spi_pci_clk_register()` creates a fixed-rate clock named from the SSP port ID and registers devm cleanup.
- `lpss_dma_filter()` matches DMA channels by DMA device and attaches `dw_dma_slave` private data.
- `pxa2xx_spi_pci_probe()` and `pxa2xx_spi_pci_remove()` bridge PCI lifecycle to `pxa2xx_spi_probe()` and `pxa2xx_spi_remove()`.

## Control flow

Probe enables the PCI device with managed PCI helpers, allocates `pxa2xx_spi_controller`, maps BAR 0 into the embedded `ssp_device`, and dispatches to the PCI-ID-specific setup callback. Setup chooses SSP type and port ID, number of chip selects, clock rate, and DMA parameters. LPSS and Merrifield paths locate the companion DMA PCI function and set DesignWare DMA request metadata.

After setup, probe marks the PCI device bus-master capable, allocates one IRQ vector, stores it in `ssp->irq`, and calls the shared PXA2xx core probe. Runtime PM autosuspend is configured after successful core registration.

Remove forbids runtime PM, forces a noresume get, and calls the shared core removal path.

## Dependencies

The file depends on PCI managed resource APIs, fixed-rate clock provider registration, runtime PM, DMA engine/DesignWare DMA platform data, and the shared PXA2xx declarations in `spi-pxa2xx.h`. It also imports the `SPI_PXA2xx` namespace because the core probe/remove and PM ops are exported from `spi-pxa2xx.c`.

## Integration points

- Registered as PCI driver `pxa2xx_spi_pci`.
- PCI ID table maps Intel device IDs to setup configs.
- Uses `pxa2xx_spi_pm_ops` from the shared core as the PCI driver PM operations.
- Feeds `struct ssp_device` and `struct pxa2xx_spi_controller` to `pxa2xx_spi_probe()`.
- Provides DMA filters and DMA request IDs used by `spi-pxa2xx-dma.c`.

## Risks

- Many device IDs share setup paths but differ in port IDs, chip-select counts, DMA request IDs, and clock rates; wrong mapping affects transfers or DMA.
- `pci_get_slot()` results are registered with devm cleanup; companion DMA device discovery must succeed on DMA-enabled variants.
- Fixed-rate clocks are synthetic; incorrect rates propagate into SPI divisor calculations in the core.
- Remove relies on the shared core to unregister and release DMA/IRQ, while PCI managed resources handle mappings.

## Test/build signals

Build requires PCI, clock provider, DMA engine, DesignWare DMA platform data, and the PXA2xx SPI core. Runtime signals are successful PCI BAR mapping, fixed clock registration, IRQ vector allocation, shared core probe success, and DMA channel setup in the core on DMA-capable devices.
