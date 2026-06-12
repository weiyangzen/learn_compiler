# Research: sources/linux/drivers/thermal/thermal_trace.h

## Purpose
This trace header defines ftrace events for thermal zone temperature sampling, cooling-device updates, trip crossings, and power-estimation/limit paths used by CPU and devfreq cooling.

## Important APIs/Data Structures
Trace events include `thermal_temperature`, `cdev_update`, `thermal_zone_trip`, `thermal_power_cpu_get_power_simple`, `thermal_power_cpu_limit`, `thermal_power_devfreq_get_power`, and `thermal_power_devfreq_limit`. It also exports enum names for thermal trip types via `TRACE_DEFINE_ENUM()`.

## Control Flow
There is no normal control flow; each `TRACE_EVENT` defines fast assignment and print formatting for tracepoint calls elsewhere in the thermal subsystem. When tracing is enabled, callers populate event fields such as zone id, temperature, cooling device type, power, load, and frequency limits.

## Dependencies
It uses Linux tracepoint infrastructure, `TRACE_SYSTEM thermal`, `TRACE_INCLUDE_FILE thermal_trace`, and `include/trace/define_trace.h`. It depends on thermal trip enum values from public thermal headers.

## Integration Points
Thermal helpers and governors call these tracepoints to expose runtime behavior to ftrace/perf tooling. Power allocator and cooling drivers use the power trace events to explain power estimates and constraints.

## Risks
Trace format strings and field layouts are observable interfaces for tooling; changing them can break scripts. Array sizes such as fixed `load[cpus]` or frequency arrays must match call-site counts.

## Test/Build Signals
Build signal is trace header generation without duplicate `TRACE_SYSTEM` conflicts. Runtime signal is visible events under tracing filesystems and meaningful records during thermal polling, trip crossing, and cooling decisions.
