# Research: sources/linux/tools/perf/pmu-events/arch/x86/sierraforest/virtual-memory.json

## Purpose

This JSON file defines Sierra Forest core PMU virtual-memory aliases for perf. It contains 17 events covering demand load and store DTLB misses, second-level TLB hits, completed page walks by page size, page-walk pending cycles, instruction TLB misses, and load-head retirement with a DTLB miss.

## Important APIs/Data Structures

The file is a JSON array of event objects. Every entry includes `BriefDescription`, `Counter`, `EventCode`, `EventName`, `SampleAfterValue`, and `UMask`; entries with longer semantics also include `PublicDescription`.

All entries use core counters `0,1,2,3,4,5,6,7`. Important families are `DTLB_LOAD_MISSES`, `DTLB_STORE_MISSES`, `ITLB_MISSES`, and `LD_HEAD`. Page-walk aliases distinguish completed walks for 4K pages, 2M or 4M pages, all completed walks, and cycles with page walks pending.

## Control Flow

The file is declarative. Perf's event-table generation parses the JSON and creates core PMU aliases. Runtime collection maps the selected alias to `EventCode`, `UMask`, and sampling period defaults from `SampleAfterValue`.

The event names encode whether the source is a load, store, instruction fetch, or load-head retirement condition. For TLB miss families, suffixes select STLB hits, completed walks, page-size-specific completed walks, or pending page-walk cycles.

## Dependencies

The table depends on Sierra Forest core PMU support for the listed event codes `0x08`, `0x49`, `0x85`, and `0x05`. It also depends on perf preserving the per-event sampling thresholds, because load and store miss events use different `SampleAfterValue` defaults.

## Integration Points

These aliases integrate with perf's Sierra Forest core event catalog. They are useful with frontend events when ITLB misses stall instruction fetch, with memory-controller events when page walks generate memory traffic, and with pipeline events when translation misses explain retirement or backend pressure.

## Risks

Page-walk events may include page walks that fault, as described for several aliases, so they are not pure successful-translation counters. Pending-cycle events count occupancy in the page miss handler rather than a number of misses. Load, store, and instruction events use different event codes and sampling thresholds, so merging them without normalization can distort comparisons.

## Test/Build Signals

The file parses as valid JSON and contains 17 entries. Build checks should verify that all events expose counters `0,1,2,3,4,5,6,7` and retain `SampleAfterValue`. Runtime smoke tests should confirm `perf list` exposes aliases such as `DTLB_LOAD_MISSES.STLB_HIT`, `DTLB_STORE_MISSES.WALK_PENDING`, `ITLB_MISSES.WALK_COMPLETED_4K`, and `LD_HEAD.DTLB_MISS_AT_RET`.
