# Research: sources/linux/drivers/iio/accel/bma220_spi.c

## Purpose
This is the SPI transport wrapper for Bosch BMA220. It initializes the SPI regmap and delegates device setup and IIO registration to the shared BMA220 core.

## Important APIs/data structures
`bma220_spi_probe()` uses exported `bma220_spi_regmap_config` and `bma220_common_probe()`. The driver defines SPI, OF, and ACPI match tables.

## Control flow
Probe creates a devm SPI regmap, reports regmap creation failures with `dev_err_probe()`, and calls `bma220_common_probe()` with `spi->irq`. Module registration uses `module_spi_driver()`.

## Dependencies
The file depends on SPI, regmap, module/device matching, Linux types, and `bma220.h`. It imports namespace `IIO_BOSCH_BMA220`.

## Integration points
It matches SPI ID `"bma220"`, OF compatible `"bosch,bma220"`, and ACPI ID `"BMA0220"`. PM hooks come from exported `bma220_pm_ops`; all IIO behavior lives in the core.

## Risks
The SPI regmap config's read flag and register map must match hardware. Unlike I2C, this wrapper does not configure the watchdog after common probe, so bus-specific behavior differs intentionally or by omission.

## Test/build signals
Build signals include SPI registration, ACPI/OF table compilation, PM ops linkage, and namespace import. Runtime signals are SPI regmap creation, common probe success, optional IRQ-triggered capture, and PM suspend/resume operation.
