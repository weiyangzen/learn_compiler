# Research: sources/linux/tools/perf/pmu-events/arch/x86/tigerlake/counter.json

## Purpose

This JSON file describes Tiger Lake PMU counter inventory for perf. Unlike event-list files, it declares how many fixed and generic counters exist for each PMU unit class.

## Important APIs and Data Structures

The file is an array of three records with `Unit`, `CountersNumFixed`, and `CountersNumGeneric`. `core` declares 4 fixed counters and 8 generic counters. `ARB` declares no fixed counters and 2 generic counters. `CLOCK` declares 1 fixed counter and no generic counters.

## Control Flow

Perf table generation consumes this as metadata rather than as selectable events. The counter counts inform scheduling and validation for events defined in the other Tiger Lake JSON files. When an event lists eligible counters, this inventory helps determine whether the target unit can host the requested event set.

## Dependencies

The file depends on Tiger Lake PMU topology and on perf treating counter inventory files separately from event arrays. Its `Unit` names must line up with the units used by event files and by runtime PMU discovery.

## Integration Points

The `core` entry supports the Tiger Lake cache, frontend, memory, floating-point, pipeline, and other event files that list core counter ranges. The `ARB` and `CLOCK` entries document additional unit-level counter capacity for events that target arbitration or clock-style PMUs.

## Risks

If these counts diverge from hardware or kernel PMU discovery, perf may over-schedule events, reject valid event groups, or compute misleading multiplexing decisions. The file mixes numeric and string JSON values for counts, so parsers must normalize both forms correctly.

## Test/Build Signals

Build signals include successful parsing as counter metadata and generated tables retaining all three units. Runtime signals include event grouping behavior consistent with 8 generic core counters plus fixed counters, and no parser warnings from the mixed string/integer representation of `CountersNumFixed`.
