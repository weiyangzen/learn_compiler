# Research: sources/linux/drivers/dpll/zl3073x/spi.c

## Purpose
This file is the SPI transport wrapper for the ZL3073x family. It matches supported devices, sets up regmap over SPI, allocates the shared device object, and forwards probe to the common core.

## Important APIs/Data Structures
The key function is `zl3073x_spi_probe()`. The file also contains SPI ID and OF match tables and the `struct spi_driver` registered through `module_spi_driver()`.

## Control Flow
Probe allocates `zl3073x_dev`, initializes `zldev->regmap` with `devm_regmap_init_spi()`, and then calls `zl3073x_dev_probe()`. All teardown is managed by device-managed allocations and the module framework.

## Dependencies
It depends on exported core symbols from `core.c`, the SPI subsystem, and regmap SPI support.

## Integration Points
This is the SPI sibling of `i2c.c`; both are thin transport adapters over the same core driver.

## Risks
As with the I2C wrapper, most risk is around transport match tables and regmap setup rather than local logic.

## Test/Build Signals
Successful build with `CONFIG_ZL3073X_SPI`, clean symbol resolution against the `"ZL3073X"` namespace, and working SPI probe are the main signals.
