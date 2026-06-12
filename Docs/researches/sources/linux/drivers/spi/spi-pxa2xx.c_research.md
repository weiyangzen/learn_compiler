# Research: sources/linux/drivers/spi/spi-pxa2xx.c

## Purpose

This file is the shared PXA2xx SSP SPI controller core. It supports multiple SSP variants, including classic PXA, CE4100, Quark X1000, MMP2, Merrifield, and Intel LPSS SSPs. It registers a `spi_controller`, performs per-device setup, manages chip select, configures clocks and thresholds per transfer, handles PIO and DMA completion, and exports probe/remove/PM operations for PCI and platform glue.

## Important APIs/data structures

- `struct chip_data` caches per-device CR1, Quark DDS rate, generic threshold bits, and LPSS/Merrifield FIFO thresholds.
- `struct lpss_config` describes LPSS private-register offsets, FIFO thresholds, chip-select selection fields, and clock-gating quirks.
- Core state is `struct driver_data` from `spi-pxa2xx.h`, containing SSP pointer, controller info, interrupt/DMA masks, active transfer pointers, byte width, read/write handlers, and optional target ready GPIO.
- SPI controller hooks include `setup()`, `cleanup()`, `pxa2xx_spi_set_cs()`, `pxa2xx_spi_transfer_one()`, `pxa2xx_spi_target_abort()`, `pxa2xx_spi_handle_err()`, `pxa2xx_spi_unprepare_transfer()`, and `pxa2xx_spi_fw_translate_cs()`.
- Exported APIs are `pxa2xx_spi_probe()`, `pxa2xx_spi_remove()`, and `pxa2xx_spi_pm_ops`.

## Control flow

`pxa2xx_spi_probe()` allocates host or target controller state, initializes SPI framework capabilities, sets variant-specific bits-per-word and interrupt/DMA masks, requests the shared IRQ, optionally sets up DMA, enables the SSP clock, writes default SSP registers, configures LPSS private registers if present, sets chip-select count, optionally requests a target ready GPIO, and registers the controller.

`setup()` allocates per-device `chip_data`, selects FIFO thresholds by SSP variant, validates CE4100 chip-select range, configures target-mode CR1 bits if needed, stores LPSS/Merrifield threshold values, and encodes CPOL/CPHA/loopback into CR1.

`pxa2xx_spi_transfer_one()` flushes the controller, assigns transfer buffers, computes bytes-per-word, chooses read/write helpers, computes clock divisors, prepares either DMA or interrupt mode, programs FIFO thresholds and variant-specific registers, disables/re-enables SSP around configuration, primes target-mode TX data if needed, and finally enables service requests/interrupts. PIO completion is driven by `ssp_int()` and `interrupt_transfer()`, while DMA completion is delegated to `spi-pxa2xx-dma.c`.

Error handling resets interrupts/status, disables SSP, and stops DMA if active. Remove unregisters the controller, disables SSP and clock, releases DMA, and frees the IRQ. PM ops suspend/resume the SPI controller and SSP clock.

## Dependencies

The core depends on PXA SSP register definitions/helpers from `linux/pxa2xx_ssp.h`, SPI core internals for transfer mapping behavior, DMA support via sibling file declarations, clocks, GPIO descriptors for target ready signaling, runtime PM, and platform/controller data supplied by PCI or platform glue.

## Integration points

- Exported namespace `SPI_PXA2xx` is consumed by `spi-pxa2xx-pci.c` and `spi-pxa2xx-platform.c`.
- Uses DMA helpers from `spi-pxa2xx-dma.c`.
- Receives `struct ssp_device` and `struct pxa2xx_spi_controller` from glue drivers.
- Registers regular host or target SPI controllers depending on `platform_info->is_target`.
- Uses firmware chip-select translation for LPSS BYT/BSW ACPI numbering.

## Risks

- Variant-specific register masks and thresholds are dense; mistakes can break only one hardware family.
- DMA and PIO share IRQ handling, and DMA overrun races are handled cooperatively with `spi-pxa2xx-dma.c`.
- Quark clocking uses fractional DDS calculations, so rate changes must preserve divisor bounds.
- LPSS chip-select control uses private registers and timing delays; dynamic clock-gating quirks can affect delay-only or no-data transfers.
- Target mode has separate setup, FIFO priming, and optional GPIO signaling.

## Test/build signals

Build requires PXA SSP definitions and the companion glue/DMA files for full configurations. Runtime signals include successful IRQ request, optional DMA channel setup, controller registration, correct `max_speed_hz`/`min_speed_hz` derivation, no flush failures, no `"FIFO overrun"` or bad-message errors, and successful suspend/resume across both PCI and platform users.
