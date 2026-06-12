# Research: sources/linux/tools/perf/pmu-events/arch/x86/meteorlake/uncore-other.json

## Purpose

This file defines a single Meteor Lake miscellaneous uncore event for perf: `UNC_CLOCK.SOCKET`. It exposes the package-level UCLK cycle counter for the CNCU unit.

## Important APIs/Data Structures

The file is a one-element JSON array. The event object contains:

- `EventName`: `UNC_CLOCK.SOCKET`.
- `EventCode`: `0xff`.
- `Counter`: `FIXED`, identifying a fixed rather than programmable counter.
- `Unit`: `CNCU`.
- `PerPkg`: `1`, marking socket/package scope.
- `BriefDescription`: states that this is a 48-bit fixed counter counting UCLK cycles.

## Control Flow

There is no executable control flow. During perf table generation, the object becomes a named uncore event. At runtime, perf resolves the alias to the `CNCU` fixed counter and reads package-level UCLK cycles rather than programming a generic counter slot.

## Dependencies

The definition depends on perf support for fixed uncore counters, the Meteor Lake uncore `CNCU` PMU, and generated-event handling that preserves `Counter: FIXED`.

## Integration Points

The event integrates with `perf list`, `perf stat`, and any uncore metrics that need a package uncore clock denominator. It can provide a time or utilization baseline for other Meteor Lake uncore counters.

## Risks

The main risk is treating the fixed counter as programmable. The 48-bit width also matters for long-running collection because wrap handling must be correct. Since this event is package scoped, users should not interpret it as per-core elapsed cycles.

## Test/Build Signals

Validation should confirm JSON parse success and generated perf tables preserving `Counter: FIXED`, `Unit: CNCU`, and `PerPkg`. Runtime smoke tests should verify that `perf list` shows `UNC_CLOCK.SOCKET` and that `perf stat -e UNC_CLOCK.SOCKET` reads on systems exposing the Meteor Lake CNCU PMU.
