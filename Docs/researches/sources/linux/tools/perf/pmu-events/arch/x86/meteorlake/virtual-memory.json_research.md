# Research: sources/linux/tools/perf/pmu-events/arch/x86/meteorlake/virtual-memory.json

## Purpose

This file defines Meteor Lake virtual-memory and translation-related PMU events for perf. It covers DTLB load misses, DTLB store misses, ITLB misses, page-walk completion and occupancy by page size, STLB hits, and one load-head retirement event for DTLB misses.

The file contains 37 event records across `cpu_core` and `cpu_atom`.

## Important APIs/Data Structures

The JSON array is composed of event objects with these important fields:

- `EventName`: aliases in the `DTLB_LOAD_MISSES`, `DTLB_STORE_MISSES`, `ITLB_MISSES`, and `LD_HEAD` families.
- `EventCode` and `UMask`: PMU encoding for TLB miss, page-walk, and STLB-hit subevents.
- `Unit`: `cpu_core` or `cpu_atom`, with duplicate aliases where the hybrid PMUs use different encodings.
- `Counter`: counter constraints, with `cpu_core` entries generally using counters `0,1,2,3` and `cpu_atom` entries generally using `0,1,2,3,4,5,6,7`.
- `CounterMask`: used by `WALK_ACTIVE` core events to count cycles with at least one page miss handler active.
- `SampleAfterValue`: default sample period.
- `PublicDescription`: longer semantic notes for many page-walk events, including that completed page walks may end with or without a fault.

## Control Flow

There is no code flow in the file. Perf parses the JSON into generated event tables. At runtime, event selection is driven by alias name and PMU unit: perf chooses the core or atom encoding, applies the counter constraints, and programs the PMU. Events ending in `WALK_PENDING` and `WALK_ACTIVE` are cycle or occupancy style counts, while `WALK_COMPLETED_*` events count completed page walks by page size.

## Dependencies

The file depends on the perf pmu-events schema, Meteor Lake CPU-model mapping, and hybrid PMU support for `cpu_core` and `cpu_atom`. It also depends on hardware-defined TLB event encodings and page-size masks for 4K, 2M/4M, and 1G pages where available.

## Integration Points

Integration points include `perf list`, `perf stat`, `perf record`, and memory-analysis workflows that correlate page walks, STLB hits, instruction fetch translation misses, and data access translation misses. The events can feed metrics for TLB pressure, huge-page effectiveness, and virtual-memory overhead.

## Risks

Hybrid duplicate names must preserve `Unit`; collapsing duplicates would lose correct encodings. Some atom descriptions include software prefetches or EPT-walk intervals, while core descriptions may be narrower, so cross-unit comparisons require care. Page-walk completed events can include faulting walks, which can surprise users interpreting them as successful translations only. `CounterMask` on active-cycle events must be preserved because it changes the event from raw occurrence counting to cycle qualification.

## Test/Build Signals

Useful signals are JSON parse success, generated perf tables containing all 37 aliases, and `perf list` displaying both load/store DTLB and ITLB families. Runtime smoke tests should try representative core and atom aliases such as `DTLB_LOAD_MISSES.WALK_COMPLETED_4K`, `DTLB_STORE_MISSES.STLB_HIT`, and `ITLB_MISSES.WALK_PENDING`. Metric validation should verify that page-size-specific events resolve before using them in derived huge-page analysis.
