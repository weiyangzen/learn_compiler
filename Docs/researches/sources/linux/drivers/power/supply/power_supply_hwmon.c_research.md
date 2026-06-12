# Research: sources/linux/drivers/power/supply/power_supply_hwmon.c

## Purpose
This file mirrors selected power_supply numeric properties into the hwmon subsystem. It exposes voltage, current, power, and temperature channels using hwmon naming/units while delegating actual reads and writes to the underlying power_supply property callbacks.

## Important APIs/Data Structures
`struct power_supply_hwmon` stores the source power_supply and a bitmap of available power_supply properties. Conversion helpers map hwmon attributes to power_supply properties: voltage to `VOLTAGE_*`, current to `CURRENT_*`, power to `POWER_*`, and two temperature channels to battery and ambient temperature properties.

The hwmon operations are `power_supply_hwmon_is_visible`, `power_supply_hwmon_read`, `power_supply_hwmon_write`, and `power_supply_hwmon_read_string`, collected in `power_supply_hwmon_ops`. `power_supply_add_hwmon_sysfs()` registers the hwmon device, and `power_supply_remove_hwmon_sysfs()` releases the devres group.

## Control Flow
When the core asks to add hwmon support, the file opens a devres group, allocates `power_supply_hwmon`, allocates a property bitmap, sets bits for supported hwmon-mappable power_supply properties, sanitizes the power_supply name by replacing `-` with `_`, and registers a hwmon device with static channel descriptions.

Visibility checks convert each possible hwmon attribute to a power_supply property and hide attributes not present in the bitmap. Attributes are writable only if the source power_supply marks the property writable and the hwmon attribute type is allowed. Reads call `power_supply_get_property()` and convert microvolts/microamps to millivolts/milliamps and tenths of Celsius to millidegrees Celsius. Writes reverse those unit conversions and call `power_supply_set_property()`.

## Dependencies
The file depends on the hwmon subsystem, power_supply core property APIs, devres allocation, bitmap helpers, overflow checking, and the private power_supply header.

## Integration Points
`power_supply_core.c` calls `power_supply_add_hwmon_sysfs()` during registration and after extension changes, and calls `power_supply_remove_hwmon_sysfs()` during unregister or extension updates. Userspace sees the mirrored attributes under hwmon while drivers continue to implement only power_supply properties.

## Risks
The property bitmap size is based on the highest property currently used by this mapper; adding mapped properties beyond that bound would require updating the allocation. Unit conversion must remain aligned with power_supply conventions or hwmon users will see scaled values incorrectly. Writable exposure depends on both hwmon allow-listing and driver writeability, so mismatches can hide valid controls or expose writes that drivers reject. Temperature multiplication checks overflow, but voltage/current write multiplication can still reject large values with `-EOVERFLOW`.

## Test/Build Signals
Build with `CONFIG_POWER_SUPPLY_HWMON`. Runtime signals include hwmon devices for supplies with mapped properties, sanitized hwmon names, visible labels for battery and ambient temperature only when corresponding inputs exist, correct unit scaling on reads/writes, and hwmon device recreation when power_supply extensions add or remove mapped properties.
