# Research: sources/linux/tools/perf/pmu-events/arch/x86/sandybridge/virtual-memory.json

## Purpose

This file defines Sandy Bridge virtual-memory and TLB events. Its 16 records cover DTLB load and store misses, second-level TLB hits, completed walks and walk duration, EPT walk cycles, ITLB flushes, ITLB misses, and DTLB/STLB flush activity.

## Important APIs and Data Structures

The file uses core event records with `EventName`, `EventCode`, `UMask`, `BriefDescription`, `SampleAfterValue`, and optional `PublicDescription`. Major families are `DTLB_LOAD_MISSES`, `DTLB_STORE_MISSES`, `EPT`, `ITLB`, `ITLB_MISSES`, and `TLB_FLUSH`.

The event names encode both access type and outcome, such as `MISS_CAUSES_A_WALK`, `STLB_HIT`, `WALK_COMPLETED`, and `WALK_DURATION`. This naming is important because derived metrics distinguish walk count from walk cost.

## Control Flow

There is no executable control flow. The data flow is from raw TLB/page-walk selector metadata into perf aliases, then into direct TLB diagnostics and top-down memory/front-end formulas. For example, `DTLB_LOAD_MISSES.STLB_HIT` and `DTLB_LOAD_MISSES.WALK_DURATION` feed `tma_dtlb_load` in `snb-metrics.json`.

## Dependencies

The file depends on Sandy Bridge core counter capacity from `counter.json`. It integrates with `memory.json` for page-walk and memory-latency analysis, `frontend.json` for ITLB/fetch-latency interpretation, and `snb-metrics.json` for `tma_dtlb_load`, `tma_itlb_misses`, and memory-TLB issue grouping.

## Integration Points

These aliases expose translation-related costs to perf users. They integrate with metric groups such as `MemoryTLB`, `FetchLat`, and top-down issue groups. DTLB and ITLB records help distinguish cache/memory bottlenecks from address-translation bottlenecks.

## Risks

Walk-count and walk-duration events can be confused if tooling or documentation collapses aliases by prefix. Store and load TLB events have separate families and should not be merged. EPT walk cycles are virtualization-specific, so consumers should avoid interpreting that event as a general page-walk signal.

## Test and Build Signals

The file should parse as a JSON array of 16 records. Validation should confirm all TLB event aliases are unique, metric references from `snb-metrics.json` resolve exactly, and generated metadata preserves the distinction between completed walk counts, walk duration cycles, STLB hits, and flush events.
