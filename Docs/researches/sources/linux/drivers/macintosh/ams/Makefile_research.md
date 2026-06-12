# Research: sources/linux/drivers/macintosh/ams/Makefile

## Purpose
This Makefile builds the Apple Motion Sensor driver from common core/input files and optional PMU or I2C backend files.

## Important APIs/Data Structures
The composite object is `ams.o`. `ams-y` always includes `ams-core.o` and `ams-input.o`. `ams-$(CONFIG_SENSORS_AMS_PMU)` adds `ams-pmu.o`, and `ams-$(CONFIG_SENSORS_AMS_I2C)` adds `ams-i2c.o`.

## Control Flow
When `CONFIG_SENSORS_AMS` is enabled, kbuild links `ams.o` from the always-present common files and any selected backend files.

## Dependencies
The valid combinations are constrained by the Macintosh Kconfig. The PMU backend requires PMU/ADB support, while the I2C backend requires I2C support.

## Integration Points
It sits under `drivers/macintosh/Makefile` via `obj-$(CONFIG_SENSORS_AMS) += ams/` and packages all AMS implementation variants into one module or built-in object.

## Risks
If both backend configs are disabled while `SENSORS_AMS` is enabled, the common code would build without a usable transport path. If both are enabled, probe ordering in `ams-core.c` chooses I2C first, then PMU.

## Test/Build Signals
Successful build produces `drivers/macintosh/ams/ams.o` with symbols from selected backend files. Modpost should resolve `ams_i2c_init()` and/or `ams_pmu_init()` only when their configs are compiled.
