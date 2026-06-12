# Research: sources/linux/drivers/thermal/gov_step_wise.c

## Purpose
This governor performs incremental thermal throttling. It raises or lowers cooling-device target states one step at a time based on trip thresholds and temperature trend.

## Important APIs/Data Structures
The main helpers are `get_target_state()`, `thermal_zone_trip_update()`, and `step_wise_manage()`. They operate on `struct thermal_instance`, `struct thermal_trip_desc`, and `enum thermal_trend`.

## Control Flow
For each eligible trip, `step_wise_manage()` calls `thermal_zone_trip_update()` with the trip threshold. That helper determines whether the zone is throttling and obtains the trend. Each instance gets a target adjusted toward upper or lower bounds according to trend and current target. A second pass updates each cooling device.

## Dependencies
It depends on public thermal APIs, `thermal_core.h`, min/max helpers, and thermal tracepoints.

## Integration Points
`THERMAL_GOVERNOR_DECLARE()` registers the `"step_wise"` governor. It uses core-provided trip descriptors, thresholds, trend calculation, and cooling-device update routines.

## Risks
The behavior depends heavily on reliable trend reporting. Slow polling can delay step changes; overly fast polling can produce oscillation. Critical and hot trips are skipped by this governor.

## Test/Build Signals
Build with thermal governor support. Runtime signals are one-step target changes across polling intervals, trace output for trip updates, and no target changes for invalid, hot, or critical trips.
