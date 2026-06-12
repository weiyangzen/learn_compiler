# Research: sources/linux/tools/perf/pmu-events/arch/x86/silvermont/other.json

## Purpose

This JSON file defines miscellaneous Silvermont fetch-stall PMU aliases for perf. It contains two core events: `FETCH_STALL.ALL`, which counts cycles code fetch is stalled for any reason, and `FETCH_STALL.ITLB_FILL_PENDING_CYCLES`, which counts cycles stalled because an ITLB miss fill is pending.

## Important APIs/Data Structures

The file is a JSON array of two event objects. Each entry includes `BriefDescription`, `Counter`, `EventCode`, `EventName`, `PublicDescription`, `SampleAfterValue`, and `UMask`.

Both aliases use event code `0x86`, counters `0,1`, and sample-after value `200003`. The unit masks distinguish all fetch stalls (`0x3f`) from ITLB-fill-pending cycles (`0x2`).

## Control Flow

The file is declarative. Perf parses the two aliases and maps them to Silvermont core PMU encodings. Runtime selection of either alias programs event code `0x86` with the appropriate unit mask.

## Dependencies

The aliases depend on Silvermont supporting the `FETCH_STALL` event encoding and on perf's architecture-directory mapping for core events without explicit `Unit` fields. They also depend on the Silvermont generic counter limit of counters `0,1`.

## Integration Points

These events connect frontend and virtual-memory analysis. `FETCH_STALL.ITLB_FILL_PENDING_CYCLES` should be interpreted alongside ITLB page-walk events from `virtual-memory.json`, while `FETCH_STALL.ALL` can be compared with `FETCH_STALL.ICACHE_FILL_PENDING_CYCLES` from `cache.json` to separate ITLB and instruction-cache fetch stalls.

## Risks

Both events count cycles, not miss events. `FETCH_STALL.ALL` includes ITLB, instruction-cache, and other frontend reasons, so it should not be attributed to a single cause without supporting counters. The file is small, so a lost alias significantly reduces visibility into Silvermont fetch stalls.

## Test/Build Signals

The file parses as valid JSON and contains two entries. Build checks should verify both aliases use event code `0x86` and preserve their distinct unit masks. Runtime smoke tests should confirm `FETCH_STALL.ALL` and `FETCH_STALL.ITLB_FILL_PENDING_CYCLES` appear in `perf list` and can be counted on Silvermont.
