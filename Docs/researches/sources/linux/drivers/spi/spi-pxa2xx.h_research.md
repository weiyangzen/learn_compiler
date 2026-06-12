# Research: sources/linux/drivers/spi/spi-pxa2xx.h

## Purpose

This header defines the shared contract between the PXA2xx SPI core, its DMA support, and its PCI/platform glue drivers. It provides platform/controller data, core runtime state, inline SSP register helpers, status helper functions, DMA constants, and exported function declarations.

## Important APIs/data structures

- `struct pxa2xx_spi_controller` is glue-provided controller configuration: chip-select count, DMA enablement, DMA burst size, target-mode flag, DMA filter/parameters, and an embedded `ssp_device` for non-PXA enumerations.
- `struct driver_data` is the core runtime state used by `spi-pxa2xx.c` and `spi-pxa2xx-dma.c`: SSP pointer/type, SPI controller pointer, controller info, interrupt/DMA/status masks, atomic DMA-running flag, current transfer buffers, byte width, active read/write functions, active transfer handler, LPSS private register base, and optional ready GPIO.
- Inline helpers `pxa2xx_spi_read()` and `pxa2xx_spi_write()` wrap `pxa_ssp_read_reg()` and `pxa_ssp_write_reg()`.
- Inline helpers `pxa25x_ssp_comp()`, `clear_SSCR1_bits()`, `read_SSSR_bits()`, and `write_SSSR_CS()` centralize variant-specific status behavior.
- Public declarations cover `pxa2xx_spi_flush()`, all DMA helper functions, `pxa2xx_spi_probe()`, `pxa2xx_spi_remove()`, and `pxa2xx_spi_pm_ops`.

## Control flow

Glue drivers populate `struct pxa2xx_spi_controller` and `struct ssp_device`, then call `pxa2xx_spi_probe()`. The core stores these in `struct driver_data`, uses inline register helpers for all SSP register access, and calls DMA declarations from the companion DMA file when transfers are DMA-mapped. On removal, glue drivers call `pxa2xx_spi_remove()`. PM users reference `pxa2xx_spi_pm_ops`.

The header also shapes status handling: `pxa25x_ssp_comp()` identifies classic-compatible SSPs, while `write_SSSR_CS()` preserves alternate frame mask bits for CE4100 and Quark when clearing status.

## Dependencies

The header depends on DMA engine types, IRQ return types, size constants, generic type declarations, and `linux/pxa2xx_ssp.h` for SSP register constants, `struct ssp_device`, and SSP type enumeration.

## Integration points

- Included by `spi-pxa2xx.c`, `spi-pxa2xx-dma.c`, `spi-pxa2xx-pci.c`, and `spi-pxa2xx-platform.c`.
- Exports the shared API consumed under the `SPI_PXA2xx` module namespace.
- Defines `DMA_ALIGNMENT`, `MAX_DMA_LEN`, and `DEFAULT_DMA_CR1`, which drive controller DMA behavior.

## Risks

- Changes to `struct driver_data` affect both core and DMA files.
- `struct pxa2xx_spi_controller` is the ABI-like internal contract for glue drivers; fields must be initialized consistently before core probe.
- Variant helper logic in `pxa25x_ssp_comp()` and `write_SSSR_CS()` affects status clearing and bits-per-word decisions across multiple hardware families.
- DMA constants are shared assumptions between SPI core mapping and DMA descriptor preparation.

## Test/build signals

Build success across the core, DMA, PCI, and platform files is the primary signal for this header. Runtime signals are indirect: correct probe through both glue paths, DMA enablement using declared helpers, status clearing without losing CE4100/Quark alternate frame bits, and clean PM operation via exported `pxa2xx_spi_pm_ops`.
