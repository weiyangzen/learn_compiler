# Research: sources/linux/drivers/hwmon/sy7636a-hwmon.c

## Purpose

This file implements a platform hwmon driver for the SY7636A PMIC thermistor readout. It exposes one temperature input.

## Important APIs and Data Structures

The driver stores the parent regmap as hwmon drvdata. `sy7636a_read()` reads `SY7636A_REG_TERMISTOR_READOUT` and reports the register value multiplied by 1000 as millidegrees Celsius. `sy7636a_is_visible()` exposes only `hwmon_temp_input`.

## Control Flow

Probe obtains the parent regmap, enables the `vcom` regulator, registers a hwmon device named `sy7636a_temperature`, and returns any registration error. Read callbacks access the parent regmap directly.

## Dependencies

The driver depends on the SY7636A MFD header, platform devices, regmap, regulator consumer APIs, and hwmon.

## Integration Points

The platform driver name and module alias are `sy7636a-temperature`, so it is expected to be instantiated by the SY7636A MFD parent. The hwmon chip advertises thermal-zone registration support.

## Risks

Temperature scaling assumes one register count equals one degree Celsius; any calibration or signed encoding must be handled by the parent hardware definition. Probe hard-requires the `vcom` regulator enable, so temperature monitoring is coupled to that rail. Missing parent regmap returns `-EPROBE_DEFER`.

## Test and Build Signals

Build requires MFD SY7636A, regmap, regulator, platform, and hwmon support. Tests should cover deferred probe on missing regmap, regulator enable failure, successful registration, regmap read failure, and raw-to-millidegree conversion.
