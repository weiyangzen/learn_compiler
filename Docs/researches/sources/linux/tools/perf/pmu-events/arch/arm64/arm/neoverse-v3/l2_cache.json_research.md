# Research: sources/linux/tools/perf/pmu-events/arch/arm64/arm/neoverse-v3/l2_cache.json

## Purpose
This source file is a perf PMU event-table fragment for the Arm Neoverse V3 core PMU. It documents level 2 cache accesses, refills, writeback, and prefetch effects and contributes 18 JSON object(s) to the Arm64 pmu-events database.
The primary entries covered here are `L2D_CACHE_L1HWPRF`, `L2D_CACHE_REFILL_L1HWPRF`.

## Important APIs/Data Structures
- The file is a top-level JSON array; each object uses the schema keys `ArchStdEvent`, `BriefDescription`, `EventCode`, `EventName`, `PublicDescription`.
- `ArchStdEvent` is the dominant data structure in this file. It references standard Arm event identifiers such as `L2D_CACHE`, `L2D_CACHE_REFILL`, `L2D_CACHE_WB`, `L2D_CACHE_RD`, `L2D_CACHE_WR`, `L2D_CACHE_REFILL_RD`, `L2D_CACHE_REFILL_WR`, `L2D_CACHE_WB_VICTIM`, `L2D_CACHE_WB_CLEAN`, `L2D_CACHE_INVAL`, `L2D_CACHE_LMISS_RD`, `L2D_CACHE_RW`, `L2D_CACHE_PRFM`, `L2D_CACHE_MISS`, `L2D_CACHE_REFILL_PRFM`, `L2D_CACHE_HWPRF` and lets the generator import canonical codes/descriptions.
- Raw event records pair `EventName` with `EventCode`; representative mappings include `L2D_CACHE_L1HWPRF=0x1B8`, `L2D_CACHE_REFILL_L1HWPRF=0x1B9`.

## Control Flow
There is no executable control flow in this JSON file. The effective flow is data driven: perf tooling parses the array, validates object fields, resolves any architectural aliases, and emits event or metric records into the generated PMU lookup tables.
For raw event entries, runtime control continues when a user selects the `EventName`; perf maps it to the encoded event selector and asks the PMU driver to program a counter.

## Dependencies
- perf pmu-events JSON ingestion expects the top-level array of event/metric objects.
- `ArchStdEvent` entries depend on the common Arm architectural event catalog for canonical codes and names.
- Raw events depend on PMU driver support for the listed `EventCode` values and perf name resolution for `EventName`.

## Integration Points
Perf folds this table into the Arm64 PMU event map for the matching CPU implementation. Entries referenced by `ArchStdEvent` are resolved during pmu-events generation, while raw records are emitted directly into the generated perf event database.

## Risks
- `ArchStdEvent` aliases depend on the shared perf event dictionary; stale or renamed aliases break lookup even when this JSON parses.
- Raw `EventCode` values and `EventName` strings must match the PMU driver encoding; duplicate names or wrong hex values silently produce misleading counts.

## Test/Build Signals
- JSON parse success is the first signal; this file loaded as a top-level array during this research pass.
- A perf pmu-events build should regenerate the event database without schema errors, unknown architectural aliases, duplicate names, or unresolved metric inputs.
- Runtime smoke testing should include `perf list` visibility for the named events and a small `perf stat -e` run on matching hardware or a test environment that exposes the PMU.
