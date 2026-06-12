# Research: sources/linux/drivers/mmc/host/of_mmc_spi.c

## Purpose
`of_mmc_spi.c` is a small OpenFirmware/software-node adapter for the generic MMC-over-SPI driver. It synthesizes `struct mmc_spi_platform_data` from firmware properties so `mmc_spi` can use voltage masks, card-detect IRQ setup, polling fallback, and high-speed capability flags without board-file platform data.

## Important APIs and Data Structures
`struct of_mmc_spi` wraps `struct mmc_spi_platform_data` plus a `detect_irq`. `mmc_spi_get_pdata()` allocates and fills this wrapper, stores `&oms->pdata` in `dev->platform_data`, and is exported for the MMC SPI driver. `mmc_spi_put_pdata()` releases the wrapper and clears platform data. `of_mmc_spi_init()` and `of_mmc_spi_exit()` are callback hooks assigned into platform data when a card-detect IRQ exists.

## Control Flow
When `mmc_spi_get_pdata()` is called, it returns existing platform data if present or if the device lacks firmware description. Otherwise it allocates `of_mmc_spi`, parses the voltage OCR mask with `mmc_of_parse_voltage()`, uses `spi->irq` as card-detect interrupt, and either installs threaded IRQ init/exit callbacks or sets `MMC_CAP_NEEDS_POLL`. It then reads `cap-sd-highspeed` and `cap-mmc-highspeed` booleans into capability bits. `mmc_spi_put_pdata()` reverses the allocation for firmware-created platform data.

## Dependencies
The file depends on SPI core types, MMC core/host helpers, IRQ request/free APIs, firmware property helpers, and `linux/spi/mmc_spi.h`. It assumes the parent MMC SPI driver has already associated an `mmc_host` with the SPI device via `dev_get_drvdata()`.

## Integration Points
The direct integration points are the exported `mmc_spi_get_pdata()` and `mmc_spi_put_pdata()` symbols. The generated platform-data callbacks let the MMC SPI host request a threaded card-detect IRQ using the driver-provided IRQ handler and MMC private pointer. Firmware integration is intentionally narrow: voltage parsing and two high-speed properties are the only capability translations in this file.

## Risks
The wrapper is recovered through `container_of(dev->platform_data, struct of_mmc_spi, pdata)`, so `mmc_spi_put_pdata()` must only be used for platform data created by this file. A missing or invalid OCR property makes allocation fail. If `spi->irq` is zero or negative, the card-detect path silently becomes polling. The IRQ request uses `IRQF_ONESHOT` with no primary handler, so it relies on the supplied threaded handler being valid.

## Test and Build Signals
Build signals are successful compilation with `CONFIG_OF`, SPI, and MMC SPI support, plus exported symbol resolution for `mmc_spi_get_pdata()` and `mmc_spi_put_pdata()`. Runtime signals include correct OCR mask parsing, `MMC_CAP_NEEDS_POLL` when no IRQ is supplied, threaded IRQ registration/removal on card-detect-capable hardware, and high-speed capability bits matching firmware properties.
