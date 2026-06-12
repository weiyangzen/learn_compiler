# Research: sources/linux/drivers/thermal/thermal_debugfs.h

## Purpose
This header defines the thermal core debugfs hook surface. It lets thermal core code call debug instrumentation for cooling-device registration, thermal-zone registration, trip crossings, resume, and trip-stat updates while compiling to no-ops when `CONFIG_THERMAL_DEBUGFS` is disabled.

## Important APIs/Data Structures
The exported declarations are `thermal_debug_init()`, `thermal_debug_cdev_add()`, `thermal_debug_cdev_remove()`, `thermal_debug_cdev_state_update()`, `thermal_debug_tz_add()`, `thermal_debug_tz_remove()`, `thermal_debug_tz_resume()`, `thermal_debug_tz_trip_up()`, `thermal_debug_tz_trip_down()`, and `thermal_debug_update_trip_stats()`. The API works with `struct thermal_zone_device`, `struct thermal_cooling_device`, and `struct thermal_trip`.

## Control Flow
There is no runtime logic in the enabled branch beyond declarations. In the disabled branch, each hook is a `static inline` empty function, so callers can invoke debug hooks unconditionally without runtime checks.

## Dependencies
The header depends on thermal core type definitions being visible to callers. The implementation side is selected by `CONFIG_THERMAL_DEBUGFS`; otherwise only inline stubs are emitted.

## Integration Points
Thermal core registration, trip handling, resume, and cooling state update paths include this header to publish debugfs state without making debugfs mandatory.

## Risks
Because disabled hooks are silent no-ops, missing debugfs support can hide observability differences during testing. The header also assumes callers pass live thermal objects; actual validation must be in the implementation.

## Test/Build Signals
Build coverage is primarily conditional compilation with `CONFIG_THERMAL_DEBUGFS=y` and `n`. Runtime signal for the enabled path is presence and updating of thermal debugfs entries during zone and cooling-device activity.
