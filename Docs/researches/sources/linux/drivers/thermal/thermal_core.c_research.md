# Research: sources/linux/drivers/thermal/thermal_core.c

## Purpose
This file is the core implementation of the Linux thermal subsystem. It manages thermal governors, thermal zones, cooling devices, trip crossing logic, polling, cooling-device binding, critical shutdown handling, sysfs/hwmon integration, debugfs hooks, netlink notifications, and suspend/resume coordination.

## Important APIs and Data Structures
Global state includes IDAs for thermal zones and cooling devices, lists of zones/cooling devices/governors, core locks, the default governor, suspend state, and the thermal workqueue. Exported APIs include governor registration, thermal-zone registration/unregistration, cooling-device registration/unregistration, zone updates, zone enable/disable, trip temperature mutation, critical-temperature lookup, and zone lookup helpers. Runtime behavior centers on `struct thermal_zone_device`, `struct thermal_cooling_device`, `struct thermal_trip_desc`, `struct thermal_governor`, and `struct thermal_instance`.

## Control Flow
`thermal_init()` initializes debugfs, netlink, the workqueue, compiled-in governors, and the thermal class. Zone registration validates inputs, allocates a flexible thermal-zone object, copies trips into descriptors, initializes lists and polling work, binds a governor, creates sysfs/hwmon/threshold state, registers the device, binds existing cooling devices, runs the first update, sends create notifications, and adds debugfs. `__thermal_zone_device_update()` reads the current temperature, handles retry/backoff on read failures, tracks trip crossings through sorted reached/high/invalid lists, updates thresholds and hardware trips, invokes the governor, updates debug stats, and schedules polling. Cooling-device registration validates ops, creates a class device, initializes sysfs/debugfs, adds it to the global list, and binds it to existing zones via `should_bind`.

## Dependencies
The core depends on Linux device/class infrastructure, IDA/list/mutex/workqueue primitives, reboot/hardware-protection helpers, thermal sysfs helpers, thermal hwmon, thermal netlink, thermal thresholds, thermal tracepoints, and optional thermal debugfs/statistics support.

## Integration Points
Thermal sensor drivers register zones through this file; cooling providers register cooling devices here; governors register here and are called from zone updates. Device-tree thermal helpers ultimately feed zone and cooling-device registration into these APIs. PM notifiers call `thermal_pm_prepare()` and `thermal_pm_complete()` to suspend polling and restart zone handling after resume.

## Risks
Lock ordering between global list locks, zone locks, and cooling-device locks is central to correctness. Trip list transitions must preserve ordering and hysteresis semantics or governors receive wrong crossing events. Temperature read failures back off and can disable zones with critical trips, so driver return codes have system-level consequences. Registration failure paths mix device lifetime, completions, and manual frees and require careful cleanup discipline.

## Test and Build Signals
Build signals include successful `postcore_initcall` setup with selected governors and thermal class registration. Runtime signals include `/sys/class/thermal` devices, governor policy changes, trip notifications, cooling-device binding sysfs links, hwmon exposure when enabled, netlink sampling, debugfs stats when configured, correct critical-trip shutdown action, and stable suspend/resume polling behavior.
