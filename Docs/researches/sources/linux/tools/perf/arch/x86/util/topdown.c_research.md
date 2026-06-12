# Research: sources/linux/tools/perf/arch/x86/util/topdown.c

## Purpose
This file implements x86 helpers for Intel topdown metrics in perf. It detects support for performance metrics, identifies slots and topdown metric raw events, determines sample-read eligibility, and can insert a synthetic slots leader event for metric groups.

## Important APIs/Data Structures
- `topdown_sys_has_perf_metrics()` probes the raw/core PMU for a `slots` event and caches the result.
- `arch_is_topdown_slots()` identifies the raw slots event using config `0x0400` and `config1 == 0`.
- `arch_is_topdown_metrics()` identifies raw topdown metric events in the `0x80-0x87` umask range.
- `arch_topdown_sample_read()` checks whether a topdown group with a slots leader contains metric events.
- `topdown_insert_slots_event()` clones an evsel's attributes into a new `slots` evsel and links it into a list.

## Control Flow
Support detection runs once and searches for a core PMU by `PERF_TYPE_RAW`. Event classifiers are direct attribute checks. Sample-read checks first require perf-metrics support and a slots leader, then walks the leader's evlist group for a non-leader topdown metric event. Insertion allocates a new evsel from the metric event's attr, changes only the raw config to slots, copies CPU maps and relevant scheduling/accounting fields, names it `slots`, sets the same leader, and appends it.

## Dependencies
The file depends on perf evlist/evsel, PMU/PMU-list utilities, generic topdown utilities, and the x86 local `evsel.h`/`topdown.h` declarations.

## Integration Points
Generic stat/topdown code calls these architecture hooks when building or interpreting topdown event groups. The inserted slots event integrates into normal evlist group ordering and uses the same PMU and CPU maps as its metric event.

## Risks
The raw config masks are architecture-specific constants; incorrect masks would misclassify events. `topdown_insert_slots_event()` copies selected evsel fields manually, so new evsel state added elsewhere may need explicit propagation. `strdup("slots")` is not checked for failure after allocation.

## Test/Build Signals
Build signal is successful x86 perf stat compilation. Runtime signals include topdown groups automatically gaining a slots event, `arch_topdown_sample_read()` returning true only for slots-led groups with metric members, and correct behavior when the PMU lacks a `slots` event.
