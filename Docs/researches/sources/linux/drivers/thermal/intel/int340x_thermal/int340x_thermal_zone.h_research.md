# Research: sources/linux/drivers/thermal/intel/int340x_thermal/int340x_thermal_zone.h

## Purpose
This header defines the common data structures and exported helper interface for INT340x ACPI thermal zones. It is the contract between participant drivers and `int340x_thermal_zone.c`.

## Important APIs/Data Structures
`INT340X_THERMAL_MAX_ACT_TRIP_COUNT` limits active trip discovery to ten active ACPI trips, and `INT340X_THERMAL_MAX_TRIP_COUNT` adds critical, hot, and passive trips. `struct int34x_thermal_zone` holds the ACPI device, auxiliary trip count, thermal-zone pointer, caller private data, and optional LPAT table. Inline helpers set/get private data and forward `thermal_zone_device_update()`.

## Control Flow
There is no standalone control flow in this header. Participant drivers call `int340x_thermal_zone_add()` during probe, use `int340x_thermal_zone_device_update()` from ACPI notify paths, optionally call `int340x_thermal_update_trips()` on trip-change notifications, and call `int340x_thermal_zone_remove()` during teardown.

## Dependencies
The header depends on ACPI LPAT declarations and the thermal core types included by users of the header. The concrete implementation is in `int340x_thermal_zone.c`.

## Integration Points
This contract is used by INT3402/INT3403 participant drivers and by processor thermal reporting. It allows callers to supply a custom `get_temp` callback while preserving ACPI trip management.

## Risks
The `INT340X_THERMAL_MAX_TRIP_COUNT` macro lacks parentheses around the addition, so expression contexts must be simple. Inline update assumes `tzone` and `tzone->zone` are valid.

## Test/Build Signals
Build signals include successful compilation of all INT340x users against the prototypes and `struct int34x_thermal_zone`. Runtime behavior is indirectly validated by zone registration, notification forwarding, and trip updates in the C implementation.
