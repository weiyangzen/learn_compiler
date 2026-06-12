# Research: sources/linux/drivers/thermal/thermal_helpers.c

## Purpose
This file provides shared helper logic for thermal zones and cooling devices: reading temperatures, deriving trends, checking trip/cooling bindings, updating cooling-device states, and exposing slope/offset defaults.

## Important APIs/Data Structures
Important APIs are `get_tz_trend()`, `thermal_trip_is_bound_to_cdev()`, `__thermal_zone_get_temp()`, `thermal_zone_get_temp()`, `thermal_cdev_update()`, `thermal_cdev_update_nocheck()`, `thermal_zone_get_slope()`, and `thermal_zone_get_offset()`. The code operates on `struct thermal_zone_device`, `struct thermal_trip`, `struct thermal_trip_desc`, `struct thermal_cooling_device`, and `struct thermal_instance`.

## Control Flow
Temperature reads go through `thermal_zone_get_temp()`, which validates the zone, locks it with `guard(thermal_zone)`, calls `__thermal_zone_get_temp()`, and rejects invalid sentinel temperatures. The internal helper invokes `tz->ops.get_temp()` and, when emulation is enabled, substitutes `tz->emul_temperature` only while the real temperature is below the critical trip. Cooling-device updates scan all bound `thermal_instance` targets, choose the highest requested cooling state, call the device `set_cur_state()` callback, and then notify netlink, stats, debugfs, and tracepoints.

## Dependencies
It depends on `thermal_core.h`, `thermal_trace.h`, device/sysfs helpers, and thermal notifier/debug/stat functions supplied by other thermal core files.

## Integration Points
Thermal governors and sysfs/netlink frontends use these helpers for consistent temperature reads and cooling-state updates. Drivers indirectly see this through their `get_temp`, `get_trend`, and `set_cur_state` callbacks.

## Risks
Correct locking is essential: `__thermal_zone_get_temp()` and `__thermal_cdev_update()` assume callers hold the appropriate locks. Emulation deliberately cannot mask critical hardware temperatures, but tests must cover that boundary. Cooling state aggregation uses the maximum target, so a stale `thermal_instance` target can overcool.

## Test/Build Signals
Useful build signals are `CONFIG_THERMAL`, `CONFIG_THERMAL_EMULATION`, and tracepoint compilation. Runtime checks include temp sysfs reads, governor-driven cooling transitions, netlink cooling events, and trace `cdev_update` records.
