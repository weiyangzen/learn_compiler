# Research: sources/linux/drivers/thermal/gov_fair_share.c

## Purpose
This governor distributes thermal throttling among bound cooling devices according to trip level, thermal-zone trip count, cooling-device max state, and instance weight.

## Important APIs/Data Structures
The file uses thermal trip descriptors and thermal instances from `thermal_core.h`. `get_trip_level()` finds the highest crossed trip. `fair_share_throttle()` computes a target for each instance and updates its cooling device.

## Control Flow
`fair_share_manage()` computes the current crossed-trip level, then walks eligible trips. Each instance target is calculated from crossed-trip ratio and instance weight, clamped by its upper bound, and applied through `thermal_cdev_update_nocheck()`.

## Dependencies
It depends on public thermal APIs, thermal core internals, and thermal tracepoints.

## Integration Points
`THERMAL_GOVERNOR_DECLARE()` exposes the `"fair_share"` governor. Thermal zones with weighted cooling maps use instance weights to influence throttle distribution.

## Risks
The formula is simple and can under- or over-throttle if trip count or weights do not reflect actual cooling capacity. It ignores critical/hot trips and invalid-temperature trips.

## Test/Build Signals
Build with thermal governor infrastructure. Runtime signals are trace events for crossed trips and cooling targets changing proportionally as higher trips are crossed or weights differ.
