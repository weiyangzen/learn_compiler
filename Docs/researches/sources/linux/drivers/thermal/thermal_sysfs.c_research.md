# Research: sources/linux/drivers/thermal/thermal_sysfs.c

## Purpose
This file builds the sysfs interface for thermal zones and cooling devices. It exposes temperatures, modes, policies, trips, zone parameters, cooling states, optional emulation, and optional cooling-device statistics.

## Important APIs/Data Structures
Public APIs include `thermal_zone_create_device_groups()`, `thermal_zone_destroy_device_groups()`, `thermal_cooling_device_setup_sysfs()`, `thermal_cooling_device_destroy_sysfs()`, `thermal_cooling_device_stats_update()`, `thermal_cooling_device_stats_reinit()`, `trip_point_show()`, `weight_show()`, and `weight_store()`. `struct cooling_dev_stats` tracks transitions, time in state, and transition tables when `CONFIG_THERMAL_STATISTICS` is enabled.

## Control Flow
Zone attribute handlers read or mutate fields through thermal core helpers and zone callbacks. `create_trip_attrs()` allocates three attributes per trip: type, temp, and hysteresis, with write permissions controlled by trip flags. Cooling-device attributes expose type, max state, and current state; writes validate range and call `set_cur_state()`. Statistics setup allocates a single block containing the stats object, time array, and transition table, then sysfs readers update timing under spinlock.

## Dependencies
It depends on `thermal_core.h`, sysfs/device APIs, jiffies/ktime, string helpers, and optional configs `CONFIG_THERMAL_EMULATION` and `CONFIG_THERMAL_STATISTICS`.

## Integration Points
Thermal core registration assigns `tz->device.groups` and `cdev->device.groups` using these helpers. Governor binding sysfs files use `trip_point_show()` and `weight_store()` to expose per-instance binding metadata.

## Risks
Trip writes must guard against invalid temperatures and hysteresis underflow around `THERMAL_TEMP_INVALID`. Transition tables can exceed `PAGE_SIZE`; the code disables display with `-EFBIG` after warning. The stats attribute group uses a shared static slot, so setup ordering and memory pressure can affect whether stats appear.

## Test/Build Signals
Runtime signals are populated `/sys/class/thermal/thermal_zone*/` and `/sys/class/thermal/cooling_device*/` attributes, successful mode/policy/trip updates, optional `emul_temp`, and optional `stats/` files with sensible transition counts.
