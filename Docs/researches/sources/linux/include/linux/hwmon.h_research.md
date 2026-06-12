# Research: sources/linux/include/linux/hwmon.h

## Purpose
This header defines the modern hardware monitoring class interface. It enumerates sensor types and per-type attributes, provides bitmask macros for declarative channel configuration, defines driver callbacks, and declares hwmon device registration, notification, locking, and name-sanitizing helpers.

## Important APIs/Data Structures
`enum hwmon_sensor_types` covers chip, temperature, voltage input, current, power, energy, humidity, fan, PWM, and intrusion sensors. Each sensor type has an attribute enum and `HWMON_*` bit macros used in channel configuration arrays. `struct hwmon_ops` contains visibility, read, read-string, and write callbacks. `struct hwmon_channel_info` describes a sensor type plus a NULL-terminated config array, and `HWMON_CHANNEL_INFO()` creates static descriptors. `struct hwmon_chip_info` ties operations to all channel descriptors. Registration APIs include deprecated group-based helpers and preferred `hwmon_device_register_with_info()` / `devm_hwmon_device_register_with_info()`.

## Control Flow
A driver builds channel info arrays using `HWMON_CHANNEL_INFO()`, implements `hwmon_ops`, and registers a device with chip info. The hwmon core walks configured channel attributes, asks `visible` or `is_visible` for permissions, and routes sysfs reads/writes through the relevant callback with sensor type, attribute, and channel. Drivers can notify userspace via `hwmon_notify_event()` and serialize device-specific accesses with `hwmon_lock()` and `hwmon_unlock()`.

## Dependencies
The header depends on `linux/bitops.h`, driver core `struct device`, and optional attribute groups. It is independent of a specific bus and is used by I2C, platform, PCI, and other sensor drivers.

## Integration Points
It integrates with the hwmon sysfs class, thermal registration through `hwmon_device_register_for_thermal()`, devres-managed device lifecycle, uevent/sysfs notifications, and sensor drivers that expose measurement and control attributes.

## Risks
Channel config arrays must be zero-terminated; missing termination can make the core read past static data. Callback availability must match configured readable, string, and writable attributes. Names containing `-`, `*`, whitespace, or newlines must be sanitized before registration. Deprecated registration helpers still exist but bypass the structured interface.

## Test/Build Signals
Build drivers using declarative chip info and legacy group registration. Runtime signals include expected sysfs attribute sets and permissions, correct callback dispatch, notification delivery, thermal registration behavior, sanitized names, and locking around concurrent reads/writes.
