# Research: sources/linux/include/linux/hwmon-sysfs.h

## Purpose
This header provides legacy hwmon sysfs attribute helper structures and macros for sensor drivers. It packages `device_attribute` with one or two numeric indices so common show/store callbacks can identify a sensor channel and subattribute.

## Important APIs/Data Structures
`struct sensor_device_attribute` embeds `struct device_attribute` and an integer `index`. `struct sensor_device_attribute_2` adds `u8 index` and `u8 nr`. Conversion macros `to_sensor_dev_attr()` and `to_sensor_dev_attr_2()` recover the containing structure from a `device_attribute`. `SENSOR_ATTR*` macros construct attribute initializers, and `SENSOR_DEVICE_ATTR*` macros define concrete global attribute objects in read-only, write-only, or read-write forms.

## Control Flow
Drivers declare sensor attributes using these macros. When sysfs invokes a show or store callback, the callback converts the incoming `device_attribute` to the sensor-specific wrapper and uses `index` and optionally `nr` to dispatch to the proper channel or limit register.

## Dependencies
The header depends on `linux/device.h` for sysfs device attributes and `linux/kstrtox.h`, commonly needed by store callbacks parsing numeric input.

## Integration Points
It integrates with the hwmon class, sysfs attribute groups, and older sensor drivers that predate the declarative `hwmon_chip_info` interface in `hwmon.h`.

## Risks
Macros create named global objects, so duplicate names in one translation unit will fail. Incorrect permissions or show/store function names produce compile or sysfs behavior issues. The two-index wrapper uses `u8`, so large channel numbers cannot be represented there.

## Test/Build Signals
Build sensor drivers using all RO/RW/WO macro variants. Runtime signals include correct sysfs file permissions, callback dispatch to the intended channel, and parsing behavior for writable attributes.
