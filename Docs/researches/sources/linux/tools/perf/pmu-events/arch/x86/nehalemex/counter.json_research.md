# Research: sources/linux/tools/perf/pmu-events/arch/x86/nehalemex/counter.json

## Purpose

`counter.json` defines the Nehalem EX core PMU counter inventory for perf. It is metadata rather than a collectable event table: it states that the `core` PMU has 4 fixed counters and 4 generic programmable counters.

The file gives perf's pmu-events infrastructure scheduling capacity information for Nehalem EX.

## Important APIs and Data Structures

The file is a JSON array containing one dictionary with `Unit`, `CountersNumFixed`, and `CountersNumGeneric`.

The single object is `Unit: core`, `CountersNumFixed: 4`, and `CountersNumGeneric: 4`. It intentionally has no `EventName`, `EventCode`, `UMask`, or `SampleAfterValue`.

## Control Flow

There is no executable control flow. Perf's event-generation path reads this as PMU capability metadata rather than as an event alias.

At runtime, scheduling uses this kind of inventory to reason about how many fixed and generic events can be collected together, and whether counter-constrained aliases from sibling event files can be placed.

## Dependencies

The file depends on perf's support for counter metadata JSON entries. It also depends on the Nehalem EX core PMU model matching the declared four fixed and four generic counters.

Event files in the same directory implicitly depend on this counter inventory, especially files with generic counter lists such as `0,1,2,3` and files with stricter counter bindings such as offcore response or latency threshold events.

## Integration Points

This metadata integrates with `cache.json`, `floating-point.json`, `frontend.json`, `memory.json`, `other.json`, `pipeline.json`, and `virtual-memory.json` in the Nehalem EX directory.

It is also an integration point for perf scheduling diagnostics: a correctly encoded event can still fail to group if the event set exceeds available generic or fixed counter capacity.

## Risks

The primary risk is treating this file as an event table. A consumer that assumes every object has `EventName` would either fail or emit a bogus event.

Incorrect counter counts would not necessarily break parsing, but would make grouping and multiplexing decisions inaccurate. This is particularly important because Nehalem EX has files with counter-specific events.

## Test and Build Signals

Useful checks include:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/nehalemex/counter.json` reports 1 entry.
- The single object has `Unit: core`, `CountersNumFixed: 4`, and `CountersNumGeneric: 4`.
- The object intentionally has no `EventName`.
- Perf generation should accept the file as PMU counter metadata.
- Runtime scheduling behavior on Nehalem EX should be consistent with four fixed and four generic counters.
