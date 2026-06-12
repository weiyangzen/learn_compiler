# Research: sources/linux/drivers/iio/pressure/st_pressure_i2c.c

## Purpose
This file is the I2C transport wrapper for STMicroelectronics pressure sensors supported by the shared ST pressure core.

## Important APIs/Data Structures
The OF, ACPI, and I2C id tables map platform identifiers to ST pressure device names/types. `st_press_i2c_probe()` uses `st_sensors_dev_name_probe()`, `st_press_get_settings()`, `st_sensors_i2c_configure()`, `st_sensors_power_enable()`, and `st_press_common_probe()`.

## Control Flow
Probe normalizes the client name, finds matching sensor settings, allocates IIO state, stores the settings pointer, configures I2C access through the ST common helper, enables power, and delegates final initialization and registration to the common pressure core.

## Dependencies
The wrapper depends on I2C, IIO, ST common sensor APIs, ST I2C common configuration, module tables, and `st_pressure.h`.

## Integration Points
It binds many OF compatibles such as `st,lps22hb-press`, `st,lps33hw`, and `st,lps22df`, plus ACPI id `SNO9210`. The common core owns all IIO ABI and sensor configuration after the bus is configured.

## Risks
Probe is name-driven; if `st_sensors_dev_name_probe()` does not map OF/ACPI/modalias names as expected, settings lookup fails with `-ENODEV`. Power enable happens before common probe, so failures after that rely on managed helper cleanup.

## Test/Build Signals
Build with I2C and `IIO_ST_SENSORS`. Runtime tests should cover at least one old `-press` compatible and one newer non-suffixed compatible, ACPI match if available, raw reads, and buffer operation when IRQ is declared.

