# Research: sources/linux/tools/perf/tests/event_update.c

## Purpose
This test validates synthesis of perf event attribute update records for unit, scale, name, and CPU map changes.

## Important APIs and Data Structures
Callback processors inspect `perf_record_event_update` records. `event_name` embeds `perf_tool` plus expected event name for the name callback. The test uses a default evlist and first evsel with an allocated id of `123`.

## Control flow
`test__event_update` creates an evlist, allocates and registers an ID, sets `evsel->unit`, synthesizes and validates unit update, sets scale and validates scale update, initializes a tool and validates name update, replaces `pmu_cpus` with `1,2,3`, then validates CPU update.

## Dependencies
It depends on evlist/evsel internals, CPU map reconstruction, synthetic event APIs, and perf tool initialization.

## Integration points
Registered as `DEFINE_SUITE("Synthesize attr update", event_update)`.

## Risks
The test mutates evsel internals directly, including freeing/replacing unit and pmu CPU maps. Floating-point equality for `0.123` assumes exact preservation through the update structure.

## Test and Build Signals
Runtime signal is `perf test "Synthesize attr update"` returning `Ok`.
