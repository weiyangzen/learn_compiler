# Research: sources/linux/include/trace/events/hwmon.h

## Purpose
`hwmon.h` defines hwmon tracepoints for sysfs attribute show/store operations and string-valued reads.

## Important APIs/data structures
- `TRACE_SYSTEM` is `hwmon`.
- Trace events: `hwmon_attr_show_string`, `hwmon_attr_show`, `hwmon_attr_store`
- Event classes/templates: `hwmon_attr_class`
- `hwmon_attr_class` captures attribute index, name, and numeric value; `hwmon_attr_show_string` captures label/string output.

## Control flow
hwmon sysfs handlers emit show/store traces around attribute access, with a separate event for string returns.

## Dependencies
- Direct includes: `linux/tracepoint.h`, `trace/define_trace.h`
- Uses `linux/tracepoint.h`; attribute names and values come from hwmon core/device callbacks.

## Integration points
Supports debugging hardware monitor sysfs interactions, sensor values, and driver attribute behavior.

## Risks
Attribute reads can be frequent; string buffers must be valid at trace assignment time.

## Test/build signals
Build validates trace macros in hwmon call sites; runtime signal is `events/hwmon/*` while reading or writing hwmon sysfs attributes.
