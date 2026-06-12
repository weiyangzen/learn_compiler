# Research: sources/linux/drivers/iio/common/cros_ec_sensors/Makefile

## Purpose
This Makefile maps ChromeOS EC IIO config symbols to module objects and composes the shared core module from core logic plus tracepoint definitions.

## Important APIs/Data Structures
`cros-ec-sensors-core-objs` includes `cros_ec_sensors_core.o` and `cros_ec_sensors_trace.o`. Config symbols build `cros-ec-sensors-core.o`, `cros_ec_sensors.o`, `cros_ec_lid_angle.o`, and `cros_ec_activity.o`.

## Control Flow
kbuild compiles the core object list when `CONFIG_IIO_CROS_EC_SENSORS_CORE` is enabled. Other objects are built independently according to their feature symbols but rely on the core symbol dependency from Kconfig.

## Dependencies
It depends on the C files in this directory and the Kconfig symbols defined in the same directory.

## Integration Points
The resulting modules provide shared exports and platform drivers used by ChromeOS EC sensorhub device creation.

## Risks
If `cros_ec_sensors_trace.o` is omitted from the core module, tracepoint creation and references from `cros_ec_sensors_core.c` can fail. Object naming uses hyphen/underscore conventions that must match module import and aliases.

## Test/Build Signals
Build with each ChromeOS EC IIO config enabled and check module/object names. Tracepoint availability under the `cros_ec` trace system validates the core object composition.
