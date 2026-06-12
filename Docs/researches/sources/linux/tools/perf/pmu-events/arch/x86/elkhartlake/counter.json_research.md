# Research: sources/linux/tools/perf/pmu-events/arch/x86/elkhartlake/counter.json

## Purpose

This JSON file declares the PMU counter inventory for the Elkhart Lake core PMU. It tells perf that the `core` unit has three fixed counters and four generic programmable counters.

The file is small but important because event scheduling, multiplexing, and counter constraint handling depend on the declared counter capacity.

## Important APIs/Data Structures

The top-level structure is a one-element JSON array. The object has `Unit`, `CountersNumFixed`, and `CountersNumGeneric` fields. For Elkhart Lake, the values are `core`, `3`, and `4`.

Unlike event-category JSON files, there are no `EventName`, `EventCode`, `UMask`, or description fields. This is hardware-capacity metadata rather than an event definition table.

## Control Flow

At build time, perf's pmu-events tooling reads this counter record and includes it in the generated model metadata. At runtime, perf's event scheduler uses the counter inventory together with event-specific `Counter` constraints from other JSON files to decide whether an event set can be programmed together or must be multiplexed.

There is no file-local control flow. The array simply maps a PMU unit name to counter counts.

## Dependencies

This file depends on the perf pmu-events parser recognizing counter metadata files. Its values must remain consistent with Elkhart Lake PMU hardware and with the `Counter` fields used in sibling event files such as `cache.json`, `pipeline.json`, and `virtual-memory.json`.

It also depends on the x86 perf backend's convention for fixed versus generic counters, including fixed counter use by events such as retired instructions and unhalted clocks in other category files.

## Integration Points

The metadata integrates with generated perf tables, event grouping, and counter availability reporting. It is a cross-cutting dependency for all Elkhart Lake event category files because most programmable event records constrain themselves to generic counters `0,1,2,3`.

It also indirectly affects user-visible behavior: a valid event group can fail or multiplex if this counter inventory is too small or too large relative to actual hardware.

## Risks

Incorrect counter counts would create hard-to-debug scheduling behavior. Overstating counters could cause perf to attempt impossible event groups, while understating counters could force unnecessary multiplexing or reject valid groups.

The values are strings, matching the local JSON convention. Changing them to numeric values may appear harmless but could break tooling if the parser expects the existing string representation.

## Test/Build Signals

The basic source signal is that the file parses as a one-record JSON array with `Unit=core`, `CountersNumFixed=3`, and `CountersNumGeneric=4`. Build validation is successful perf pmu-events generation. Runtime validation is that Elkhart Lake perf event groups schedule consistently with four programmable core counters and three fixed counters.
