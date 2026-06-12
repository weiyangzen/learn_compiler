# Research: sources/linux/drivers/iio/common/hid-sensors/Makefile

## Purpose
This Makefile builds the HID sensor IIO common modules selected by Kconfig.

## Important APIs/Data Structures
`obj-$(CONFIG_HID_SENSOR_IIO_COMMON)` builds `hid-sensor-iio-common.o`, and `hid-sensor-iio-common-y` maps that module to `hid-sensor-attributes.o`. `obj-$(CONFIG_HID_SENSOR_IIO_TRIGGER)` builds `hid-sensor-trigger.o`.

## Control Flow
kbuild compiles the attribute helper module and trigger module independently according to config symbols.

## Dependencies
It depends on the adjacent C files and Kconfig symbols. The trigger module imports symbols from the attributes module.

## Integration Points
HID IIO drivers link against the exported namespaces from these modules for common attribute parsing, power management, and buffer setup.

## Risks
If module composition changes, exported namespace imports in users may break. The trigger object has a `MODULE_IMPORT_NS("IIO_HID_ATTRIBUTES")`, so the common module must be available when trigger is built.

## Test/Build Signals
Build with both config symbols enabled and confirm both modules link. Namespace import warnings/errors are useful signals for dependency regressions.
