# Research: sources/linux/drivers/thermal/thermal_hwmon.c

## Purpose
This file exposes thermal zones through the hwmon subsystem. Thermal zones with the same sanitized type share one hwmon device, with one `tempN_input` attribute per zone and optional `tempN_crit` attributes.

## Important APIs/Data Structures
The public APIs are `thermal_add_hwmon_sysfs()`, `thermal_remove_hwmon_sysfs()`, and `devm_thermal_add_hwmon_sysfs()`. Local structures are `struct thermal_hwmon_device`, `struct thermal_hwmon_attr`, and `struct thermal_hwmon_temp`. Global state is `thermal_hwmon_list` protected by `thermal_hwmon_list_lock`.

## Control Flow
`thermal_add_hwmon_sysfs()` looks up or creates an hwmon device by thermal-zone type, allocates a per-zone temp entry, creates `tempN_input`, optionally creates `tempN_crit` if `get_crit_temp()` succeeds, then links the entry into global lists. Removal performs the inverse: find the type device and temp entry, remove sysfs files, delete list nodes, and unregister the hwmon device when its last zone disappears. The devm helper stores the thermal zone pointer in devres so removal happens automatically.

## Dependencies
It depends on `linux/hwmon.h`, `linux/thermal.h`, `thermal_hwmon.h`, and `thermal_core.h`. It imports the `HWMON_THERMAL` namespace.

## Integration Points
Thermal drivers or common thermal registration code can call the normal or devm API to add standard hwmon attributes. Attribute reads delegate back to `thermal_zone_get_temp()` or the zone `get_crit_temp()` op.

## Risks
Name sharing by type means duplicate types aggregate under one hwmon device; incorrect counts or partial cleanup can leave mismatched `tempN` numbering. `thermal_remove_hwmon_sysfs()` rechecks critical-temp support, so a dynamic failure of `get_crit_temp()` could skip removing a previously created crit file.

## Test/Build Signals
Build requires hwmon thermal support. Runtime signals include `/sys/class/hwmon/.../tempN_input`, optional `tempN_crit`, successful devres cleanup on driver unbind, and absence of list/debug warnings on repeated register/remove cycles.
