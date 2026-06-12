# Research: sources/linux/tools/perf/pmu-events/arch/x86/arrowlake/uncore-cache.json

## Purpose

`uncore-cache.json` defines Arrow Lake uncore cache-box events for perf. It is a small table with two `HAC_CBO` events that count table-of-requests allocation activity: all allocations and demand-read allocations.

The file lets users and derived metrics observe package-level cache/coherency pressure outside the core PMUs.

## Important APIs and Data Structures

The file is a JSON array of two event dictionaries. Both entries use the common uncore event fields `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Counter`, `Unit`, and `PerPkg`.

Both events are scoped to `Unit: HAC_CBO`, use counters `0,1`, and are package-level events with `PerPkg: 1`. The event names are `UNC_HAC_CBO_TOR_ALLOCATION.ALL` and `UNC_HAC_CBO_TOR_ALLOCATION.DRD`.

## Control Flow

There is no local executable control flow. Perf parses the JSON during pmu-events generation, registers the two uncore event aliases, and resolves user requests to the `HAC_CBO` uncore PMU when Arrow Lake uncore devices are present.

At runtime, perf schedules the package-level counter, collects counts for the selected TOR allocation class, and reports either direct event counts or any derived metric that references the event.

## Dependencies

The table depends on perf's uncore PMU support and the Arrow Lake `HAC_CBO` unit name. It also depends on correct interpretation of `PerPkg`, because these counters represent package scope rather than per-logical-CPU core scope.

The event encoding depends on `EventCode: 0x35` plus unit masks `0x8` for all allocations and `0x1` for demand-read allocations.

## Integration Points

This file integrates with the Arrow Lake pmu-events directory as the cache-oriented uncore event source. It complements core cache events and the Arrow Lake uncore interconnect and memory files.

The event names are exposed through `perf list` and can be selected in `perf stat -e` using the matching uncore PMU. Package-level aggregation is part of the interface: callers should expect one count per package instance, not one count per CPU thread.

## Risks

Because the file is tiny, most risk is in metadata accuracy. A wrong `Unit` or `PerPkg` value would make the event unavailable or make aggregation misleading. The two events share the same event code but differ by `UMask`; a mask swap would silently invert the meaning of all-versus-demand-read allocation counts.

Uncore availability can vary by platform configuration, so tooling must tolerate systems where the `HAC_CBO` PMU is absent or differently enumerated.

## Test and Build Signals

Validation signals include:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/arrowlake/uncore-cache.json` reports 2 entries.
- Both entries have `Unit: HAC_CBO`, `Counter: 0,1`, and `PerPkg: 1`.
- The event names are limited to `UNC_HAC_CBO_TOR_ALLOCATION.ALL` and `UNC_HAC_CBO_TOR_ALLOCATION.DRD`.
- Perf table generation should parse the file cleanly with the rest of Arrow Lake.
- Runtime smoke testing on matching hardware should show the events in `perf list` and allow package-level collection with the `HAC_CBO` uncore PMU.
