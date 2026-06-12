# Research: sources/linux/drivers/thermal/thermal_debugfs.c

## Purpose
This file implements debugfs support for the thermal subsystem. It records cooling-device state transitions and residency time, and records thermal-zone mitigation episodes with per-trip duration, average, minimum, and maximum temperature statistics.

## Important APIs and Data Structures
Top-level debugfs dentries are `thermal/cooling_devices` and `thermal/thermal_zones`. `struct thermal_debugfs` is the common per-object debug wrapper. `struct cdev_debugfs` stores cooling-device transition and residency hash lists. `struct cdev_record` stores transition counts or state residency. `struct tz_debugfs`, `struct tz_episode`, and `struct trip_stats` store thermal-zone mitigation history.

## Control Flow
`thermal_debug_init()` creates the debugfs tree. Cooling-device registration calls `thermal_debug_cdev_add()`, which creates files for `trans_table`, `time_in_state_ms`, `clear`, and `total_trans`; state changes call `thermal_debug_cdev_state_update()` to update transition counts and residency durations; removal clears lists and debugfs. Thermal-zone registration calls `thermal_debug_tz_add()` to create a `mitigations` file. Trip-up events start or extend a mitigation episode, trip-down events close trip durations and possibly the episode, periodic updates refresh max/min/average temperature, and resume closes any episode that was active before suspend.

## Dependencies
The file depends on debugfs, seq_file helpers, ktime, list and mutex primitives, public thermal types, and internal helpers from `thermal_core.h` such as `thermal_zone_trip_id()` and `thermal_trip_type_name()`. It is compiled meaningfully when thermal debugfs support is enabled by the surrounding configuration.

## Integration Points
`thermal_core.c` calls these hooks during cooling-device registration/removal/state updates and thermal-zone registration/removal/trip crossings/resume. The debugfs files expose internal behavior to developers without changing thermal control decisions.

## Risks
The statistics are best-effort and allocation failures silently skip debugfs for the affected object. Cooling-device transition IDs pack old/new states into 16-bit halves, so unusually large state values would collide or display poorly. Thermal-zone episode tracking assumes trip IDs remain meaningful for the lifetime of the zone; live trip reordering or mutation can make historical output harder to interpret.

## Test and Build Signals
Runtime signals include `debugfs/thermal/cooling_devices/<id>/trans_table`, `time_in_state_ms`, `total_trans`, and `clear` for cooling devices, plus `debugfs/thermal/thermal_zones/<id>/mitigations` for zones. Tests should exercise cooling state changes, trip up/down crossings, clearing cdev stats, zone removal cleanup, and suspend/resume closing active mitigation episodes.
