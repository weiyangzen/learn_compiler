# Research: sources/linux/drivers/hwmon/pmbus/stef48h28.c

## Purpose
This file implements PMBus hwmon support for the STMicroelectronics STEF48H28 digital controller/hot-swap device. It exposes a single direct-format page of voltage, current, power, and temperature telemetry.

## Important APIs/Data Structures
`stef48h28_info` is the sole driver-info structure. It declares direct formats and coefficients for VIN, VOUT, IIN, IOUT, power, and temperature, and advertises input, output, current, power, temperature, second temperature, and status groups.

## Control Flow
`stef48h28_probe()` directly calls `pmbus_do_probe()`. There are no custom read/write callbacks, so all access uses generic PMBus page selection, register reads, conversion, status handling, and hwmon sysfs creation.

## Dependencies
The driver depends on Linux I2C and module infrastructure plus the PMBus core namespace. Direct conversion correctness depends on the coefficient values in this file.

## Integration Points
It binds through I2C id `stef48h28` and OF compatible `st,stef48h28`. The feature mask is the only integration data passed to the PMBus core.

## Risks
Because no identification or model check is performed, firmware matching must be correct. Incorrect coefficients would affect all reported values, and advertised `TEMP2` support assumes the standard PMBus register is present.

## Test/Build Signals
Probe should register a hwmon device without callback fallback errors. Runtime checks should verify direct-converted sysfs telemetry for both temperature channels and all advertised status groups.
