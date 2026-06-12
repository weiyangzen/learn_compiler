# Research: sources/linux/tools/perf/pmu-events/arch/x86/arrowlake/uncore-other.json

## Purpose

`uncore-other.json` defines a single Arrow Lake miscellaneous uncore event for perf: `UNC_CLOCK.SOCKET`. It represents the package-level UCLK socket clock counter.

The file gives perf a named event for uncore clock normalization and frequency-oriented metrics.

## Important APIs and Data Structures

The file is a JSON array with one event dictionary. Its fields are `EventName`, `EventCode`, `BriefDescription`, `Counter`, `Unit`, and `PerPkg`.

The event uses `EventName: UNC_CLOCK.SOCKET`, `EventCode: 0xff`, `Counter: FIXED`, `Unit: CNCU`, and `PerPkg: 1`. The description identifies it as a 48-bit fixed counter for UCLK cycles.

## Control Flow

The JSON has no executable control flow. Perf parses it during pmu-events generation and exposes the fixed uncore clock counter as a named event. Runtime collection reads the `CNCU` fixed counter at package scope.

## Dependencies

The event depends on the Arrow Lake `CNCU` uncore PMU and fixed-counter handling in perf. It also depends on package-level aggregation semantics through `PerPkg`.

Metrics that normalize uncore activity by socket clock cycles depend on the event name and fixed-counter designation.

## Integration Points

`UNC_CLOCK.SOCKET` integrates with `perf list`, `perf stat`, and uncore metrics that need a clock denominator. It complements the cache, interconnect, and memory uncore event files by providing a timing reference for package-level activity.

## Risks

The main risk is fixed-counter metadata accuracy. If `Counter: FIXED`, `Unit: CNCU`, or package scope is wrong, perf may be unable to schedule the event or may report a count that cannot safely normalize other uncore data.

Because the file contains only one event, missing PMU support or a typo in the event name has an outsized effect on any metric that uses uncore socket clock cycles.

## Test and Build Signals

Useful checks include:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/arrowlake/uncore-other.json` reports 1 entry.
- The only event is `UNC_CLOCK.SOCKET`.
- The event has `Counter: FIXED`, `Unit: CNCU`, and `PerPkg: 1`.
- Perf generation should expose the fixed uncore event without requiring programmable counter fields.
- Runtime smoke testing should verify that `perf list` shows the event and that it can be read on hardware exposing the Arrow Lake `CNCU` PMU.
