# Research: sources/linux/tools/perf/pmu-events/arch/x86/tigerlake/virtual-memory.json

## Purpose

`virtual-memory.json` defines Tiger Lake core PMU events for TLB misses, page walks, and TLB flushes. It covers load-side DTLB misses, store-side DTLB misses, ITLB misses, page-walk activity by page size, and thread/STLB flush events.

## Important APIs/Data Structures

The file contains 22 event descriptors. Important event families are:

- `DTLB_LOAD_MISSES.*` using `EventCode` `0x08`.
- `DTLB_STORE_MISSES.*` using `EventCode` `0x49`.
- `ITLB_MISSES.*` using `EventCode` `0x85`.
- `TLB_FLUSH.DTLB_THREAD` and `TLB_FLUSH.STLB_ANY` using `EventCode` `0xbd`.

Common fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, and `PublicDescription`. Every event can use counters `0,1,2,3`, and every event has `SampleAfterValue` `100003`. `CounterMask` is present on the three `WALK_ACTIVE` events to count cycles where at least one page miss handler is active.

## Control Flow

Perf exposes the entries as selectable core PMU events. Load, store, and instruction translation misses are split into STLB-hit events, completed page walks, page-walk active cycles, page-walk pending counts, and page-size-specific completed walks. The `WALK_ACTIVE` and `WALK_PENDING` pairs share the same umask within each family but differ by `CounterMask`, so perf must preserve counter-mask semantics when encoding the event.

## Dependencies

The events depend on Tiger Lake core PMU encodings for translation-related events. They also depend on perf honoring counter masks and sampling periods. Tiger Lake derived metrics in `tgl-metrics.json` reference TLB behavior through metrics such as `tma_dtlb_load`, `tma_dtlb_store`, `tma_load_stlb_miss_*`, `tma_store_stlb_miss_*`, and `tma_itlb_misses`.

## Integration Points

These events integrate with `perf list` virtual-memory categories, direct `perf stat -e` measurement, sampling workflows that use `SampleAfterValue`, and the Tiger Lake TMA metric hierarchy. They provide the raw signals for diagnosing data and instruction translation bottlenecks and for separating 4K, 2M/4M, and 1G page behavior where the hardware exposes it.

## Risks

Several events share event code and umask values, making the `CounterMask` field essential for distinguishing active-cycle events from pending-count events. Misinterpreting `WALK_COMPLETED` as only successful translations would be wrong because descriptions note that walks may end with or without a fault. Page-size support differs by family: ITLB entries include 2M/4M and 4K completions but not a 1G-specific entry in this file. Sampling periods are uniform and may not suit all workloads.

## Test/Build Signals

Signals include JSON parsing success, generated perf event tables containing all 22 translation events, and correct encoding of `CounterMask` for `DTLB_LOAD_MISSES.WALK_ACTIVE`, `DTLB_STORE_MISSES.WALK_ACTIVE`, and `ITLB_MISSES.WALK_ACTIVE`. Runtime smoke tests can use TLB-stressing workloads and check that STLB hit, page-walk, and flush counters are selectable on counters `0` through `3`.
