# Research: sources/linux/drivers/net/ethernet/intel/ixgbe/ixgbe_sysfs.c

## Purpose
`ixgbe_sysfs.c` adds ixgbe hardware-monitoring sysfs support for thermal sensors. It creates read-only hwmon attributes for each populated sensor's location label, current temperature, caution threshold, and maximum operating threshold, then registers an hwmon device with grouped attributes.

## Important APIs and Data Structures
- Show callbacks are `ixgbe_hwmon_show_location`, `ixgbe_hwmon_show_temp`, `ixgbe_hwmon_show_cautionthresh`, and `ixgbe_hwmon_show_maxopthresh`.
- `ixgbe_add_hwmon_attr` initializes one `struct hwmon_attr` entry, assigns the correct show callback, names it as `tempN_label`, `tempN_input`, `tempN_max`, or `tempN_crit`, and appends it to the hwmon attribute list.
- `ixgbe_sysfs_init` allocates `struct hwmon_buff`, initializes thermal thresholds through MAC operations, populates attributes for meaningful sensors, and calls `devm_hwmon_device_register_with_groups`.
- `ixgbe_sysfs_exit` currently delegates to an empty delete helper because resources are device-managed.

## Control Flow
Initialization first checks whether `init_thermal_sensor_thresh` exists. If thermal support is unavailable or threshold initialization reports no sensors, it exits successfully without registering hwmon. For each sensor with nonzero location, it adds caution, label, input, and critical attributes in that order. The temperature show path refreshes sensor data by calling `get_thermal_sensor_data`, converts degrees to millidegrees, and formats the value. Threshold show paths use cached threshold values and also report millidegrees.

## Dependencies
The file depends on `ixgbe.h`, `ixgbe_common.h`, and `ixgbe_type.h` for adapter, hardware, thermal sensor, and hwmon buffer structures, plus Linux module, sysfs, kobject, device, netdevice, and hwmon APIs. It requires MAC thermal operation callbacks to be populated for supported hardware.

## Integration Points
Main driver init and exit paths call `ixgbe_sysfs_init` and `ixgbe_sysfs_exit`. MAC-specific thermal operations populate `adapter->hw.mac.thermal_sensor_data`. The Linux hwmon subsystem exposes the resulting attributes under the device-managed hwmon registration.

## Risks
- The delete helper is empty, relying on devm-managed lifetime; introducing non-devm allocations would require cleanup changes.
- Attribute count depends on the fixed capacity inside `struct hwmon_buff`; adding sensors or attributes must preserve bounds.
- Temperature and thresholds are multiplied by 1000, so units assume sensor values are whole degrees Celsius.
- `sprintf` is used for sysfs output; kernel style often prefers `sysfs_emit` in newer code.

## Test and Build Signals
Build signals include hwmon support and MAC thermal callbacks. Runtime validation should check that devices without thermal sensors create no hwmon entries, devices with sensors expose `tempN_label`, `tempN_input`, `tempN_max`, and `tempN_crit`, values are in millidegrees, and repeated reads refresh current temperature without allocation or registration leaks.
