# Research: sources/linux/tools/perf/pmu-events/arch/x86/skylakex/virtual-memory.json

## Purpose

This JSON file defines Skylake-X core PMU events for virtual-memory translation behavior. It covers data TLB load misses, data TLB store misses, instruction TLB misses, EPT walk pressure, and TLB flushes.

The catalog supports analysis of translation overhead, page-walk activity, STLB hits, page-size mix, and instruction/data translation flush behavior.

## Important APIs/Data Structures

The file is a JSON array with 28 event objects. Common fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, and `PublicDescription`; `CounterMask` appears on `WALK_ACTIVE` events.

The main families are `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*`, `EPT.WALK_PENDING`, `ITLB.ITLB_FLUSH`, and `TLB_FLUSH.*`. Load, store, and instruction miss families distinguish walk-causing misses, STLB hits, completed walks, active walk cycles, pending walk cycles, and completed walks by page size (`4K`, `2M_4M`, and `1G`).

All listed events target programmable core counters `0,1,2,3`. `SampleAfterValue` values are tuned per event family, with lower periods on more important or lower-frequency walk/flush events and higher periods on common STLB-hit or pending-cycle events.

## Control Flow

The file has no procedural control flow. During perf event generation, each JSON object becomes a named core PMU event. Runtime selection maps a symbolic name such as `DTLB_LOAD_MISSES.WALK_COMPLETED_4K` to its raw event code, umask, and optional counter mask.

The measurement flow is typically hierarchical: use `MISS_CAUSES_A_WALK` or `WALK_COMPLETED` to identify translation pressure, use page-size-specific variants to attribute it, and use `WALK_ACTIVE` or `WALK_PENDING` to estimate cycle cost and parallel page-miss-handler occupancy. STLB-hit events separate second-level TLB recoveries from full page walks.

## Dependencies

The records depend on Skylake-X core PMU encodings for DTLB, ITLB, EPT, and TLB-flush events. The descriptions explicitly note Skylake behavior where EPT page-walk duration is excluded from certain load, store, and instruction walk-duration events.

The file depends on perf's standard PMU event schema and generic core counters. It also depends on architecture page-size semantics, including 4K, 2M/4M, and 1G page walk classifications.

## Integration Points

The catalog integrates with `perf stat -e` and `perf record` workflows for memory-translation diagnostics. It is a drill-down companion to cache, frontend, and memory-stall events: instruction TLB walks can explain frontend stalls, while DTLB load/store walks can explain data-side memory latency and page-size sensitivity.

`EPT.WALK_PENDING` is an integration point for virtualization analysis, because it distinguishes extended page table walks from ordinary guest or host page walks. `TLB_FLUSH.*` and `ITLB.ITLB_FLUSH` can be correlated with kernel, context-switch, shootdown, or address-space-management activity.

## Risks

`MISS_CAUSES_A_WALK` need not mean the walk completed, while `WALK_COMPLETED` can include walks ending with or without faults. Mixing these events without preserving their distinction can produce incorrect miss-rate or latency calculations.

`WALK_ACTIVE` uses `CounterMask: "1"` and counts cycles with at least one page miss handler busy, whereas `WALK_PENDING` counts per busy PMH per cycle. These are related but not interchangeable. EPT exclusions in Skylake descriptions also mean virtualization overhead can be underrepresented unless `EPT.WALK_PENDING` is measured separately.

## Test/Build Signals

The file parsed as a JSON array with 28 records and no `Unit` field, which marks these as core PMU events in the common x86 event catalog. Observed keys are `BriefDescription`, `Counter`, `CounterMask`, `EventCode`, `EventName`, `PublicDescription`, `SampleAfterValue`, and `UMask`.

Build validation should confirm pmu-events generation accepts the JSON and that representative names such as `DTLB_LOAD_MISSES.WALK_COMPLETED`, `ITLB_MISSES.STLB_HIT`, `EPT.WALK_PENDING`, and `TLB_FLUSH.STLB_ANY` are emitted for Skylake-X.
