# Research: sources/linux/tools/perf/pmu-events/arch/x86/rocketlake/uncore-other.json

## Purpose

`uncore-other.json` defines the Rocket Lake uncore clock event `UNC_CLOCK.SOCKET`. It exposes the package-level UCLK cycle counter used as an uncore timing and normalization source.

The file contains one record, so its role is narrow but important for uncore frequency and package-scope activity analysis.

## Important APIs and Data Structures

The file is a JSON array with a single event dictionary:

- `EventName`: `UNC_CLOCK.SOCKET`.
- `BriefDescription`: identifies the event as a 48-bit fixed counter for UCLK cycles.
- `EventCode`: `0xff`.
- `Counter`: `FIXED`.
- `Unit`: `CLOCK`.
- `PerPkg`: `1`.

There is no `UMask` or programmable counter list because this event is a fixed uncore clock counter.

## Control Flow

The file has no procedural control flow. Perf consumes it by generating an uncore alias for the `CLOCK` unit. When the event is selected directly or referenced by a metric, perf reads the fixed UCLK counter at package scope.

The `Counter: FIXED` field controls the runtime path: this event should be handled as a fixed uncore counter, not scheduled like an ordinary programmable event.

## Dependencies

The file depends on perf and kernel support for Rocket Lake uncore clock PMUs. It also depends on package-level handling through `PerPkg: 1`.

Metrics that estimate uncore frequency or normalize uncore activity may depend on this event or on equivalent generated uncore clock metadata.

## Integration Points

The event integrates with `perf list`, direct `perf stat` collection, and SoC or uncore metrics. In the Rocket Lake metric set, uncore frequency analysis is represented by metrics such as `UNCORE_FREQ`, which need a socket clock concept and duration or topology information.

The `Unit: CLOCK` value distinguishes this record from ARB interconnect events in `uncore-interconnect.json`.

## Risks

The main risk is treating `UNC_CLOCK.SOCKET` as a programmable event. It is a fixed counter, and losing that marker can break scheduling or produce invalid event programming.

Package scope is also significant. The counter should be interpreted as socket/package-level UCLK cycles, not as per-core work or per-thread elapsed cycles.

Because the file has only one entry, parser or generation code that assumes multiple records, `UMask`, or programmable counters would mishandle a valid PMU table.

## Test and Build Signals

Useful validation signals include:

- `jq empty sources/linux/tools/perf/pmu-events/arch/x86/rocketlake/uncore-other.json` succeeds.
- The file contains exactly one record.
- The record is `UNC_CLOCK.SOCKET` with `Unit: CLOCK`, `Counter: FIXED`, `EventCode: 0xff`, and `PerPkg: 1`.
- Generated perf event lists should preserve the fixed-counter marker and package scope.
