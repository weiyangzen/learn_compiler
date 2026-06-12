# Research: sources/linux/drivers/thermal/gov_bang_bang.c

## Purpose
This thermal governor implements hysteresis-based on/off throttling, commonly for fans. It drives cooling instances to either their lower or upper bound when trips are crossed.

## Important APIs/Data Structures
The governor operates on `struct thermal_zone_device`, `struct thermal_trip_desc`, and `struct thermal_instance`. `bang_bang_set_instance_target()` applies the target state, and `thermal_gov_bang_bang` registers `.manage`, `.trip_crossed`, and `.update_tz` callbacks.

## Control Flow
On trip crossing, the governor sets each associated cooling instance to upper or lower state depending on crossing direction. On manage, it initializes targets for eligible trips based on current zone temperature and hysteresis. `update_tz` clears cached initialization on cooling-device bind or resume.

## Dependencies
It depends on thermal core internals from `thermal_core.h` plus public thermal types.

## Integration Points
`THERMAL_GOVERNOR_DECLARE()` registers the governor with the thermal framework. Cooling devices attached to non-critical, non-hot trips receive target updates through thermal instance lists.

## Risks
This governor is intentionally binary and can oscillate if trip hysteresis is too small. It skips critical/hot trips, so safety trips must be handled elsewhere by the core. Cached `governor_data` is used as an initialization flag.

## Test/Build Signals
Build with governor support in the thermal core. Runtime signals are target transitions exactly at trip and trip-minus-hysteresis boundaries and cooling-device updates without gradual intermediate states.
