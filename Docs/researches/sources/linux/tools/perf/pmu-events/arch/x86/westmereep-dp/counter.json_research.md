# Research: sources/linux/tools/perf/pmu-events/arch/x86/westmereep-dp/counter.json

## Purpose

`counter.json` describes the Westmere-EP DP core PMU counter topology. It tells the perf event-table tooling how many fixed and generic counters are available for the `core` unit on this CPU model.

## Important APIs/Data Structures

The file contains one descriptor object:

- `Unit`: `core`
- `CountersNumFixed`: `4`
- `CountersNumGeneric`: `4`

This is metadata rather than an event list. It establishes the counter inventory that raw event descriptors in sibling Westmere-EP DP files can target through their `Counter` fields.

## Control Flow

Perf's generated PMU metadata reads this descriptor before or alongside the model event lists. Event scheduling uses the declared counter counts to understand that the core PMU has four programmable generic counters and four fixed counters. Raw events in files such as `cache.json` can then restrict themselves to subsets like `0,1` or `0,1,2,3`.

## Dependencies

The descriptor depends on the Westmere-EP DP hardware PMU exposing exactly four generic and four fixed core counters. It also depends on the perf PMU-events generator treating `counter.json` as model metadata instead of a normal event descriptor list.

## Integration Points

This file integrates with all Westmere-EP DP core event JSON files because their counter constraints are interpreted against this topology. It is especially relevant for large event groups and offcore/cache analysis where perf must decide whether requested events can be scheduled together.

## Risks

An incorrect counter count would affect scheduling decisions across the entire Westmere-EP DP model. Overstating the number of counters could let generated metadata accept impossible groups, while understating it could cause unnecessary multiplexing or rejected event groups. The file is small, so changes are easy to overlook during model updates.

## Test/Build Signals

Validation signals include JSON parsing success, generated metadata recording four fixed and four generic `core` counters, and perf scheduling behavior matching the counter restrictions in sibling event files. Runtime checks can compare `perf list`/PMU metadata with known hardware capabilities and verify that groups using up to four compatible generic core events can schedule without forced multiplexing.
