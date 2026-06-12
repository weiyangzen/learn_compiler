# Research: sources/linux/drivers/iio/humidity/hts221_spi.c

## Purpose
This file is the SPI bus front end for the HTS221 IIO driver. It creates an SPI regmap with HTS221 read/auto-increment command flags and delegates sensor behavior to the shared core.

## Important APIs/Data Structures
- `HTS221_SPI_READ` and `HTS221_SPI_AUTO_INCREMENT` define command flag bits.
- `hts221_spi_regmap_config` sets 8-bit register/value access and SPI-specific read/write flags.
- `hts221_spi_probe()` initializes regmap and calls shared `hts221_probe()`.
- Match tables cover OF `st,hts221` and SPI ID `hts221`.

## Control Flow
Probe initializes a devm SPI regmap. On success it passes the device, IRQ, modalias, and regmap to the HTS221 core. Module registration is via `module_spi_driver()`.

## Dependencies
Uses SPI, regmap-SPI, module/device ID helpers, and the HTS221 shared core namespace.

## Integration Points
Selected by `CONFIG_HTS221_SPI`; imports `IIO_HTS221`. The core handles all IIO device registration, PM, and optional IRQ/triggered buffer setup.

## Risks
Read and auto-increment flag masks must match the SPI protocol for both single- and multi-byte transfers. Like the I2C front end, this layer relies entirely on core WHOAMI and register validation.

## Test/Build Signals
Build requires `REGMAP_SPI`, SPI support, and HTS221 core. Runtime validation includes SPI regmap creation and downstream core probe success.
