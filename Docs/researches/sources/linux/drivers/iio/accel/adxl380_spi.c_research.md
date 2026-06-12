# Research: sources/linux/drivers/iio/accel/adxl380_spi.c

## Purpose
This is the SPI transport wrapper for ADXL318/ADXL319/ADXL380/ADXL382. It configures SPI regmap framing and delegates device behavior to the ADXL380 core.

## Important APIs/data structures
`adxl380_spi_regmap_config` uses 7 register bits, 1 pad bit, 8 value bits, `BIT(0)` read flag, and the core no-increment readable helper for FIFO data. SPI and OF match tables point at the four exported chip-info structures.

## Control flow
Probe retrieves chip data via `spi_get_device_match_data()`, initializes the SPI regmap, and calls `adxl380_probe()`. Driver registration is handled by `module_spi_driver()`.

## Dependencies
The file depends on SPI, regmap, module/device matching, and `adxl380.h`. It imports namespace `IIO_ADXL380`.

## Integration points
The wrapper matches ADXL318/319/380/382 device IDs and OF compatibles. The core handles regulators, named IRQ lookup, IIO registration, events, and FIFO buffering using the provided regmap.

## Risks
The SPI framing in regmap config must match hardware expectations; wrong register width, pad, or read flag breaks all core operations. As with I2C, interrupt details are resolved inside the core from firmware names.

## Test/build signals
Build signals include SPI module registration and namespace import. Runtime signals are successful SPI regmap init, core ID reads, variant-specific IIO attributes, IRQ setup, and FIFO/event operation.
