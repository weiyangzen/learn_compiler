# Research: sources/linux/drivers/hwmon/pmbus/Kconfig

## Purpose
This Kconfig fragment defines PMBus core support, the generic PMBus driver, and many chip-specific PMBus hwmon drivers.

## Important APIs/Data Structures
- `menuconfig PMBUS` enables the PMBus core and depends on I2C.
- `SENSORS_PMBUS` enables the generic PMBus device driver.
- Listed chip symbols such as `SENSORS_ACBEL_FSG032`, `SENSORS_ADM1266`, `SENSORS_ADM1275`, `SENSORS_ADP1050`, `SENSORS_APS_379`, `SENSORS_BEL_PFE`, `SENSORS_BPA_RS600`, `SENSORS_CRPS`, `SENSORS_DELTA_AHE50DC_FAN`, `SENSORS_DPS920AB`, `SENSORS_FSP_3Y`, `SENSORS_HAC300S`, `SENSORS_IBM_CFFPS`, and `SENSORS_INA233` select individual drivers.
- Some options carry extra dependencies or selects, such as `SENSORS_ADM1266` selecting `CRC8` and depending on `GPIOLIB`, and `SENSORS_IBM_CFFPS` depending on `LEDS_CLASS`.

## Control Flow
There is no runtime control flow. The menu is visible when `PMBUS` is enabled, and each tristate symbol controls a corresponding object entry in the PMBus Makefile.

## Dependencies
- All options sit under `PMBUS`, so I2C is the base dependency.
- Optional integration features include GPIO library, LED class, regulator support, and CRC8 depending on the selected driver.

## Integration Points
- Feeds `sources/linux/drivers/hwmon/pmbus/Makefile`.
- Documents module names for each chip-specific driver.
- Provides the configuration boundary between the common PMBus core and device-specific quirks.

## Risks
- Kconfig and Makefile entries must remain synchronized; a symbol without an object, or an object without a symbol, creates build or discoverability problems.
- Feature dependencies matter: for example, ADM1266 needs GPIO and CRC8 support, while IBM CFFPS needs LED class support.
- Regulator sub-options must be guarded by both the sensor driver and `REGULATOR`.

## Test/Build Signals
- Build matrix should cover `PMBUS=y/m`, generic `SENSORS_PMBUS`, and the listed chip drivers as modules and built-ins.
- Dependency checks should verify impossible combinations are hidden or rejected and that selected symbols build their documented module names.
