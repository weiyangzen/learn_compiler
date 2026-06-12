# Research: sources/linux/tools/perf/pmu-events/arch/x86/bonnell/counter.json

## Purpose

`counter.json` defines the Bonnell PMU counter inventory for perf. It is not an event table; it states that the Bonnell `core` PMU has 4 fixed counters and 2 generic counters.

This file gives the perf pmu-events infrastructure basic scheduling capacity information for the architecture.

## Important APIs and Data Structures

The file is a JSON array containing one dictionary with `Unit`, `CountersNumFixed`, and `CountersNumGeneric`.

The single object is `Unit: core`, `CountersNumFixed: 4`, and `CountersNumGeneric: 2`. There is no `EventName`, `EventCode`, or `UMask`, because no hardware event is being defined.

## Control Flow

There is no executable control flow. During pmu-events processing, perf reads this metadata as PMU capability data rather than as a collectable event. Runtime scheduling uses this kind of information to reason about how many fixed and programmable events can be collected together.

## Dependencies

The file depends on perf's support for counter metadata JSON entries. It also depends on the Bonnell core PMU model matching these counts.

Event tables in the same directory implicitly depend on this capacity information because most programmable events list counters `0,1`.

## Integration Points

This file integrates with the rest of the Bonnell pmu-events directory by describing the `core` PMU resources available to events in `cache.json`, `floating-point.json`, `frontend.json`, `memory.json`, `other.json`, `pipeline.json`, and `virtual-memory.json`.

It is also an integration point with perf scheduling diagnostics: an event can be correctly defined but impossible to group with too many other generic-counter events on a two-counter PMU.

## Risks

The main risk is treating this as an event table. Since it lacks `EventName`, consumers must parse it as counter metadata. A generator that assumes every object is an event would either fail or emit a bogus event.

Incorrect counter counts would not break JSON parsing, but could make perf scheduling decisions misleading.

## Test and Build Signals

Useful checks include:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/bonnell/counter.json` reports 1 entry.
- The single object has `Unit: core`, `CountersNumFixed: 4`, and `CountersNumGeneric: 2`.
- The object intentionally has no `EventName`.
- Perf generation should accept the file as PMU counter metadata.
- Runtime scheduling behavior on Bonnell should be consistent with two generic programmable counters and four fixed counters.
