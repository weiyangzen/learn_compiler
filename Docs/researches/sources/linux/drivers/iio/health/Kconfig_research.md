# Research: sources/linux/drivers/iio/health/Kconfig

## Purpose
This Kconfig menu defines Industrial I/O health sensor drivers, specifically heart-rate monitor and pulse-oximeter devices.

## Important APIs/Data Structures
- `config AFE4403` enables the TI AFE4403 SPI heart-rate/pulse-oximeter driver.
- `config AFE4404`, `MAX30100`, and `MAX30102` define related I2C health sensor drivers.
- Each config declares bus dependencies and selected regmap/buffer implementations.

## Control Flow
There is no runtime control flow. Configuration choices select which health sensor objects are compiled and which framework helpers are required.

## Dependencies
`AFE4403` depends on `SPI_MASTER` and selects `REGMAP_SPI`, `IIO_BUFFER`, and `IIO_TRIGGERED_BUFFER`. The other listed devices depend on I2C and select their corresponding regmap and buffer helpers.

## Integration Points
This file drives `drivers/iio/health/Makefile`, where `CONFIG_AFE4403` maps to `afe4403.o`. It groups all entries under "Health Sensors" and "Heart Rate Monitors" menus.

## Risks
Wrong dependency or select statements can build a driver without its required regmap or buffer implementation. The menu documents module names, so symbol/object naming should remain synchronized with the Makefile.

## Test/Build Signals
Useful build coverage includes `CONFIG_AFE4403=m/y` with SPI master, I2C health sensor configs, and buffer-enabled builds to confirm selected IIO helpers are available.
