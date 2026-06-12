# Research: sources/linux/tools/perf/pmu-events/arch/x86/haswell/uncore-cache.json

## Purpose

`uncore-cache.json` defines Haswell client uncore cache PMU events for LLC/CBox behavior. It describes cache lookups by request type and MESI state, cross-snoop responses, and a package clock event for socket-level uncore accounting.

## Important APIs/Data Structures

The file is a JSON array of uncore event descriptors. Key fields are `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `PerPkg`, and `BriefDescription`. The main families are `UNC_CBO_CACHE_LOOKUP.*`, `UNC_CBO_XSNP_RESPONSE.*`, and `UNC_CLOCK.SOCKET`. `Unit: CBOX` identifies CBox PMU events, and `PerPkg: 1` marks package-scoped counting.

## Control Flow

During generation, perf records these descriptors as uncore events rather than ordinary core PMU events. Runtime selection programs the CBox or socket uncore PMU with the specified event code, unit mask, and counter constraints. Package-scoped events may be counted once per package rather than once per logical CPU.

## Dependencies

The file depends on Haswell client uncore PMU support, CBox event encoding, and perf's ability to route `Unit: CBOX` events to the correct PMU instance. Metrics that reason about cache hits, snoops, or offcore behavior can depend on these event names.

## Integration Points

These events integrate Haswell's uncore cache visibility into the perf event database. They complement core cache and memory events by exposing LLC lookup state, external snoop response behavior, and socket-level clock information for package-wide analysis.

## Risks

Uncore events are sensitive to PMU-unit naming and package scope. If `Unit` or `PerPkg` is wrong, perf may schedule an event on the wrong PMU or report misleading aggregation. MESI-state masks are compact, so lookup subevents such as `ANY_MESI`, `READ_MESI`, and `WRITE_MESI` must stay consistent with their component state masks.

## Test/Build Signals

Signals include successful JSON parsing, generated uncore event tables, `perf list` showing `UNC_CBO_*` events, and `perf stat` accepting CBox events on matching Haswell hardware. Runtime checks should verify package aggregation and that socket clock counts are available through the uncore PMU path.
