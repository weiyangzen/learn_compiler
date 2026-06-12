# Research: sources/linux/drivers/thermal/gov_user_space.c

## Purpose
This governor delegates policy to user space by emitting uevents when trips are crossed rather than selecting cooling-device states itself.

## Important APIs/Data Structures
The registered `thermal_gov_user_space` supplies `.bind_to_tz` and `.trip_crossed`. `user_space_trip_crossed()` constructs `NAME`, `TEMP`, `TRIP`, and `EVENT` environment strings.

## Control Flow
Bind performs no setup and returns success. On trip crossing, the governor allocates environment variables, sends a `KOBJ_CHANGE` uevent on the thermal-zone device kobject, and frees the strings.

## Dependencies
It depends on thermal core APIs, kobject uevents, and dynamic allocation via `kasprintf()`.

## Integration Points
User-space daemons listen for the generated thermal-zone uevents and choose any policy action externally.

## Risks
Allocation failures can omit individual environment variables. This governor does not throttle by itself, so system safety depends on user-space responsiveness plus kernel critical-trip handling.

## Test/Build Signals
Build with thermal governor support. Runtime signals are `KOBJ_CHANGE` uevents with expected fields when crossing configured trips and no kernel-side cooling targets set by this governor.
