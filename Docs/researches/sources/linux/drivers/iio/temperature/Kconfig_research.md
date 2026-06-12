# Research: sources/linux/drivers/iio/temperature/Kconfig

## Purpose
This Kconfig file declares the IIO temperature sensor driver menu and build options for the temperature drivers in this directory.

## Important APIs/Data Structures
The relevant symbols include `IQS620AT_TEMP`, `LTC2983`, `MAXIM_THERMOCOUPLE`, `HID_SENSOR_TEMP`, `MAX30208`, `MAX31856`, `MAX31865`, `MCP9600`, and neighboring temperature drivers such as MLX/TMP/TSYS entries. Each option documents module naming and hardware coverage.

## Control Flow
There is no runtime flow. During configuration, users or defconfigs select tristate symbols; kbuild later compiles matching objects according to the Makefile.

## Dependencies
Dependencies encode required buses and frameworks: SPI for LTC2983, MAXIM_THERMOCOUPLE, MAX31856, and MAX31865; I2C for MAX30208, MCP9600, and several neighboring drivers; HID sensor hub for HID temperature; MFD IQS62X or COMPILE_TEST for IQS620AT. Some options select regmap or IIO buffer helpers where required.

## Integration Points
This file integrates with `drivers/iio/temperature/Makefile` and with the broader IIO Kconfig hierarchy. It also selects helper subsystems such as `HID_SENSOR_IIO_COMMON`, `HID_SENSOR_IIO_TRIGGER`, `IIO_BUFFER`, and `IIO_TRIGGERED_BUFFER`.

## Risks
Missing select/depend lines create build failures in uncommon configurations. Help text for `MAX31865` says thermocouple even though the driver is RTD-oriented. Any Makefile symbol mismatch can make a visible Kconfig option fail to build its intended object.

## Test/Build Signals
Build tests should exercise the listed options as modules under allmodconfig and selected COMPILE_TEST combinations. The expected module names in help text should match generated modules such as `ltc2983`, `maxim_thermocouple`, `hid-sensor-temperature`, `max30208`, `max31856`, `max31865`, and `mcp9600`.
