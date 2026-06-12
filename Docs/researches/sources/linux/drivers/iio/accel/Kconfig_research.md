# Research: sources/linux/drivers/iio/accel/Kconfig

## Purpose
This Kconfig file defines the IIO accelerometer driver menu and the build-time configuration symbols for accelerometer devices. In this work item, the relevant entries configure Analog Devices ADIS16201/ADIS16209 SPI inclinometer/accelerometers and ADXL313, ADXL345, and ADXL355 bus-specific drivers.

## Important APIs/Data Structures
- `menu "Accelerometers"` scopes all accelerometer driver options.
- `config ADIS16201` and `ADIS16209` depend on SPI, select the ADIS helper library, and optionally select ADIS buffer support when IIO buffers are enabled.
- Core symbols `ADXL313`, `ADXL345`, and `ADXL355` are hidden `tristate` symbols selected by their bus-specific frontends.
- `ADXL313_I2C`/`ADXL313_SPI`, `ADXL345_I2C`/`ADXL345_SPI`, and `ADXL355_I2C`/`ADXL355_SPI` depend on the relevant bus, select their shared core, and select the corresponding regmap transport.
- ADXL355 bus symbols also select `IIO_BUFFER` and `IIO_TRIGGERED_BUFFER` because the core provides triggered buffered sampling.
- ADXL345 bus symbols depend on `!INPUT_ADXL34X` to avoid two drivers claiming shared compatibles.

## Control Flow
When `drivers/iio/Kconfig` sources this file, the menu lists accelerometer drivers alphabetically. Selecting a bus-specific frontend automatically selects its hidden core symbol, which makes the shared core object build through the accelerometer Makefile. Dependency expressions restrict each entry to systems with the required bus and prevent known driver conflicts.

## Dependencies
- Parent `IIO` Kconfig scope.
- Bus subsystems: `SPI` and `I2C`.
- Regmap transport helpers: `REGMAP_I2C` and `REGMAP_SPI`.
- IIO ADIS library, IIO buffer support, and IIO triggered buffer support for selected drivers.
- `INPUT_ADXL34X` is a conflict guard for ADXL345/ADXL375 compatibles.

## Integration Points
- Supplies `CONFIG_*` symbols consumed by `drivers/iio/accel/Makefile`.
- Encodes module names documented in each help text, matching bus frontend objects and shared core modules.
- Bridges bus-specific driver selection to common core implementations for ADXL families.

## Risks
- Hidden core symbols must remain selected by all frontends; otherwise bus drivers can link against missing exported core functions.
- Incorrect `select` usage can force buffer/trigger/regmap support without necessary prerequisites.
- The `!INPUT_ADXL34X` guard is important because duplicate compatibles can lead to ambiguous device binding.
- Alphabetical ordering is noted as a local maintenance rule.

## Test/Build Signals
- `make menuconfig` should show the ADIS and ADXL frontend prompts under IIO accelerometers.
- Enabling `ADXL313_I2C`, `ADXL345_SPI`, or `ADXL355_I2C` should also enable the matching hidden core symbol.
- Build products should match help text module names such as `adxl313_i2c`, `adxl313_core`, `adxl355_spi`, and `adxl355_core`.
