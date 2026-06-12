# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwell/virtual-memory.json

## Purpose

`virtual-memory.json` is the Broadwell core PMU event table for TLB misses, page walks, EPT walks, and TLB flushes. It defines 38 aliases used by perf to analyze translation overhead for loads, stores, instruction fetches, page-walker cache levels, and flush activity.

The file is the Broadwell virtual-memory counterpart to the broader memory table: it focuses on address translation behavior rather than cache/DRAM response classes.

## Important APIs and Data Structures

The file is a JSON array of event dictionaries. Common fields are `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, `PublicDescription`, and `SampleAfterValue`.

Important event families:

- `DTLB_LOAD_MISSES.*` has 9 entries for load-side STLB hits, page-walk causes, completed walks by page size, and walk duration.
- `DTLB_STORE_MISSES.*` has 9 equivalent store-side entries.
- `ITLB_MISSES.*` has 9 instruction-translation entries for STLB hits, page-walk causes, completed walks, page sizes, and duration.
- `PAGE_WALKER_LOADS.*` has 7 entries identifying page-walker hits in L1/fill buffers, L2, L3/XSNP, and memory for DTLB and ITLB walks.
- `EPT.WALK_CYCLES`, `ITLB.ITLB_FLUSH`, `TLB_FLUSH.DTLB_THREAD`, and `TLB_FLUSH.STLB_ANY` cover virtualization-related page walks and flush attempts.

The file has 19 entries with `PublicDescription` and 25 entries with `Errata`. The errata are concentrated on page-walk related events.

## Control Flow

There is no executable control flow. Perf ingests the file as declarative event aliases.

At runtime, a selected alias maps to Broadwell PMU event code and unit mask fields. Perf programs the core PMU, applies the sample period from `SampleAfterValue` where relevant, and reports counts that can be used directly or by memory/TLB metrics.

## Dependencies

The file depends on Broadwell core PMU support for DTLB, ITLB, page-walker, EPT, and TLB flush events. It also depends on perf preserving errata metadata for documentation and generated tables.

The key hardware dependency is accurate event distinction between first-level TLB misses, second-level TLB hits, page walks, completed walks by page size, and walk-duration cycle counts.

## Integration Points

These aliases integrate with memory-latency, frontend instruction-fetch, virtualization, and operating-system analysis. Metrics can use them to separate data-side translation stalls from instruction-side translation stalls, identify page-size behavior, and relate page-walker activity to cache hierarchy levels.

`PAGE_WALKER_LOADS.*` entries bridge translation and cache analysis because they classify where page-walker loads hit. `EPT.WALK_CYCLES` provides a virtualization-specific integration point for nested translation overhead.

## Risks

Errata are the main interpretation risk. Many page-walk events carry `BDM69`, and `PAGE_WALKER_LOADS.*` entries carry `BDM69, BDM98`. Counts from those events should be interpreted with the relevant Broadwell errata in mind.

Another risk is mixing count and duration events. `*_WALK_COMPLETED*` entries count walks, while `*_WALK_DURATION` and `EPT.WALK_CYCLES` count cycles. Ratios require explicit normalization.

Page-size-specific aliases have similar names and different unit masks. A wrong `UMask` or a metric that combines 4K, 2M/4M, and 1G variants incorrectly can produce misleading page-size conclusions.

## Test and Build Signals

Useful checks include:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/broadwell/virtual-memory.json` reports 38 entries.
- Event-family distribution is 9 `DTLB_LOAD_MISSES`, 9 `DTLB_STORE_MISSES`, 9 `ITLB_MISSES`, 7 `PAGE_WALKER_LOADS`, 2 `TLB_FLUSH`, 1 `EPT`, and 1 `ITLB`.
- Key coverage includes 19 `PublicDescription` entries and 25 `Errata` entries.
- Perf generation should expose representative aliases such as `DTLB_LOAD_MISSES.MISS_CAUSES_A_WALK`, `ITLB_MISSES.WALK_DURATION`, `PAGE_WALKER_LOADS.DTLB_MEMORY`, `EPT.WALK_CYCLES`, and `TLB_FLUSH.STLB_ANY`.
