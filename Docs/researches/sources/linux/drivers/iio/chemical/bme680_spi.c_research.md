# Research: sources/linux/drivers/iio/chemical/bme680_spi.c

## Purpose
This file is the SPI transport wrapper for the Bosch BME680 shared IIO core. It implements BME680-specific paged SPI register access as a custom regmap bus and delegates sensor behavior to the core.

## Important APIs/data structures
`struct bme680_spi_bus_context` stores the SPI device and cached current memory page. `bme680_regmap_bus` provides custom `.write` and `.read` callbacks. `bme680_regmap_spi_select_page()` updates the page bit in the status register when an address crosses the SPI 7-bit page boundary.

## Control flow
Probe allocates bus context, initializes the current page as unknown, creates a devm regmap with the custom bus and shared config, then calls `bme680_core_probe()`. Each regmap read/write selects the correct page, masks or sets the SPI read/write command bit, and performs SPI transfers.

## Dependencies
The wrapper depends on SPI, generic regmap with custom bus operations, the shared BME680 header/core exports, and BME680 PM ops.

## Integration points
It binds to SPI ID `bme680` and OF compatible `bosch,bme680`, imports `IIO_BME680`, and attaches shared PM ops. The core owns IIO registration and sensor configuration.

## Risks
Page selection requires read-modify-write of only bit 4 in the status register; incorrect caching or bit handling can redirect all subsequent register accesses. SPI addresses have only seven register bits, so address masking and read flag handling are transport-critical.

## Test/build signals
Build with `CONFIG_BME680_SPI`, SPI, and REGMAP. Runtime checks include page switching across low/high register ranges, warm-boot unknown-page initialization, core chip-ID read, direct reads, buffers, and PM through the SPI driver.
