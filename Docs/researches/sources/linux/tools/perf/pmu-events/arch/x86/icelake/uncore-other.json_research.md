# Research: sources/linux/tools/perf/pmu-events/arch/x86/icelake/uncore-other.json

## Purpose

This file defines a single Ice Lake uncore event for socket UCLK cycles. It provides the package-level fixed clock counter used to measure uncore clock activity.

## Important APIs/Data Structures

The top-level structure is a JSON array with one event record. The record keys are `EventName`, `EventCode`, `Counter`, `Unit`, `PerPkg`, and `BriefDescription`. `EventName` is `UNC_CLOCK.SOCKET`, `EventCode` is `0xff`, `Counter` is `FIXED`, `Unit` is `CLOCK`, and `PerPkg` is `1`.

Unlike core events, this record has no `UMask`, sample period, or programmable counter list. Its `Counter` value indicates an uncore fixed counter, and the description states that the counter is 48-bit and counts UCLK cycles.

## Control Flow

Perf loads the record as uncore PMU metadata. When selected, event setup routes it to the package-level CLOCK unit's fixed counter rather than to a programmable core counter. The JSON file itself is declarative and has no procedural flow.

## Dependencies

The event depends on Ice Lake uncore support for the CLOCK PMU unit and on perf's handling of uncore fixed counters. Metrics in `icl-metrics.json`, such as uncore frequency, may combine clock-like uncore counts with elapsed time or die/socket topology values.

## Integration Points

`UNC_CLOCK.SOCKET` integrates with `perf list` and `perf stat` as the basic uncore socket clock event. It is a useful denominator or sanity-check event for other uncore measurements, especially when reasoning about package-level activity rather than per-core activity.

## Risks

The main risk is misclassifying this as a normal programmable event. Dropping `Unit=CLOCK`, `PerPkg=1`, or `Counter=FIXED` would change routing and likely make the event unusable. The 48-bit fixed-counter nature also matters for overflow handling and long measurements.

## Test/Build Signals

`jq` parses the file successfully as a one-entry array. Validation should confirm generated metadata preserves the fixed uncore counter fields. Runtime testing requires Ice Lake uncore PMU exposure and can use a simple `perf stat -e UNC_CLOCK.SOCKET` check while comparing nonzero counts against elapsed time.
