# Research: sources/linux/drivers/thermal/testing/zone.c

## Purpose
This file implements thermal-zone templates for the thermal core testing facility. It lets users create debugfs-backed test zone templates, add trip templates, register a real thermal zone from a template, update its temperature, and unregister or delete it.

## Important APIs and Data Structures
`struct tt_thermal_zone` stores each template: list links, trip list, debugfs directory, optional registered thermal zone, mutex, IDA, ID, initial/current temperatures, trip count, and refcount. `struct tt_trip` wraps a mutable `struct thermal_trip`. `struct tt_work` defers debugfs mutations to a workqueue. The real thermal-zone ops expose `tt_zone_get_temp()`.

## Control Flow
`tt_add_tz()` allocates a template and schedules work to create `tz<id>` with `temp` and `init_temp` files. `tt_zone_add_trip()` allocates a trip template, adds it to the template list, and schedules debugfs files for trip temperature and hysteresis. `tt_zone_reg()` copies trip templates into an array, registers a `test_tz` with `thermal_zone_device_register_with_trips()`, sets the starting temperature, and enables the zone. Writes to the template `temp` file update `tz_temp` and call `thermal_zone_device_update()`. Delete and cleanup paths unregister any live thermal zone and free trips, IDs, and debugfs entries.

## Dependencies
The file depends on debugfs, IDA, list management, mutex guards, workqueues, the generic thermal core registration APIs, and `thermal_testing.h` for the shared debugfs root and exported helper declarations.

## Integration Points
Registered test zones exercise the same thermal core path as real drivers: trips, notifications, governor management, and sysfs trip mutation. The debugfs template files provide deterministic inputs for testing thermal core behavior.

## Risks
Most debugfs changes are deferred because manipulating debugfs from inside write operations is problematic; this creates asynchronous visibility of new directories/files. Template refcounting prevents deletion while commands are operating, but concurrency changes need careful lock ordering around `tt_thermal_zones_lock` and per-zone mutexes. Trip templates are copied at registration time, so adding trips after registering does not mutate the already registered thermal-zone trip table.

## Test and Build Signals
Runtime signals include creating `tzN` directories with `addtz`, adding `trip_N_temp` and `trip_N_hyst`, registering a `test_tz` thermal zone, updating `temp` to trigger thermal core notifications, and clean unregistration/deletion. Build requires `CONFIG_THERMAL_CORE_TESTING`.
