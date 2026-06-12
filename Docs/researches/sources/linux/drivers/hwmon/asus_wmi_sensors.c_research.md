# Research: sources/linux/drivers/hwmon/asus_wmi_sensors.c

## Purpose
This driver exposes sensor readings from ASUS Ryzen-era motherboards through a vendor WMI monitoring GUID. It discovers firmware-reported sensors, groups them by hwmon type, caches per-source values, and registers a dynamic `asus_wmi_sensors` hwmon device.

## Important APIs and Data Structures
`struct asus_wmi_sensor_info` represents one firmware item with id, class, location, source, encoding type, label, and cached value. `struct asus_wmi_wmi_info` stores sensor count, per-source last update timestamps, type-indexed sensor pointer arrays, and id-indexed lookup. `struct asus_wmi_sensors` adds a mutex for cache protection.

The WMI methods are wrapped by `asus_wmi_call_method()`, `asus_wmi_get_version()`, `asus_wmi_get_item_count()`, `asus_wmi_sensor_info()`, `asus_wmi_update_buffer()`, and `asus_wmi_get_sensor_value()`. The hwmon callbacks are `asus_wmi_hwmon_read()`, `asus_wmi_hwmon_read_string()`, and `asus_wmi_hwmon_is_visible()`.

## Control Flow
The WMI driver binds to the ASUS monitoring GUID, then probe checks a DMI allowlist, verifies WMI version at least 2, gets the sensor count, initializes the cache lock, and calls `asus_wmi_configure_sensor_setup()`. Setup first counts supported sensor classes, allocates channel info and pointer arrays, rereads each sensor's metadata, stores it by hwmon type and firmware id, and registers the hwmon device.

Reads locate a sensor by type/channel, update the firmware buffer for that sensor source if the source cache is older than one second, read all sensors from that source into cache, scale raw values to hwmon units, and return labels from the firmware-provided names.

## Dependencies
The driver depends on ACPI WMI, DMI board matching, hwmon, mutexes, jiffies, and unit conversion helpers. It only supports boards in its local DMI table and firmware interfaces with version 2 or newer.

## Integration Points
It integrates with hwmon as read-only chip, temperature, voltage, current, and fan-style water-flow channels. Firmware source ids control update batching, so multiple sensors sharing a source are refreshed together. It is a WMI driver registered with `module_wmi_driver()`.

## Risks
Unsupported or malformed ACPI objects return `-EIO` and may abort setup. The global static `asus_wmi_chip_info.info` is assigned during probe, so multiple devices would need care even though the DMI/WMI target is effectively motherboard-global. Ignored sensor classes are silently excluded. Firmware source ids are indexed into a fixed three-entry timestamp array.

The local source has an apparent stray block-comment terminator before `asus_wmi_get_item_count()` and a duplicated call to `asus_wmi_sensor_info()` in setup, both relevant build/review signals.

## Test/Build Signals
Build signals include WMI and DMI table registration plus dynamic hwmon channel allocation. Runtime checks should verify DMI gating, version/count handling, correct labels, per-source cache refresh, scaling for voltage/temp/current, and graceful behavior when firmware reports unsupported sensor classes.
