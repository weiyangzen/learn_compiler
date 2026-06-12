# Research: sources/linux/tools/perf/pmu-events/arch/x86/rocketlake/virtual-memory.json

## Purpose

`virtual-memory.json` defines Rocket Lake core PMU events for address-translation behavior. It contains 22 records covering DTLB load misses, DTLB store misses, ITLB misses, page-walk activity by page size, STLB hits, page-walk pending/active cycles, and TLB flush attempts.

The file supports direct TLB analysis and feeds memory-translation metrics in Rocket Lake's TMA metric set.

## Important APIs and Data Structures

The file is a JSON array of PMU event dictionaries. Common fields are `EventName`, `BriefDescription`, `Counter`, `EventCode`, `UMask`, `SampleAfterValue`, and optional `PublicDescription`.

Event families are:

- `DTLB_LOAD_MISSES`: seven records for load STLB hits, page-walk active/pending cycles, and completed walks for all, 4K, 2M/4M, and 1G pages.
- `DTLB_STORE_MISSES`: seven parallel records for store-side translation behavior.
- `ITLB_MISSES`: six records for instruction-fetch STLB hits and code page walks, including 4K and 2M/4M page-size breakdowns.
- `TLB_FLUSH`: two records for DTLB thread flush attempts and any STLB flush attempts.

`CounterMask` appears on the `WALK_ACTIVE` records to count cycles where at least one page miss handler is active.

## Control Flow

This file is data only. Perf's use follows the standard event path:

1. Parse the JSON records and generate Rocket Lake event aliases.
2. Resolve user-selected aliases or metric references.
3. Program core PMU event code, umask, optional counter mask, and counter constraints.
4. Collect counts for TLB hits in the second-level TLB, completed page walks, page-walk occupancy, or flush attempts.
5. Expose the results directly or to derived metrics.

The load, store, and instruction families are structurally parallel, which lets metrics compare data-side and instruction-side translation costs.

## Dependencies

The file depends on Rocket Lake PMU event encodings for DTLB, ITLB, PMH, STLB, and flush events. It also depends on perf preserving `CounterMask` for active-cycle records.

It is referenced conceptually by Rocket Lake metric formulas related to `tma_dtlb_load`, `tma_dtlb_store`, `tma_itlb_misses`, `tma_code_stlb_*`, `tma_load_stlb_*`, and `tma_store_stlb_*`.

## Integration Points

The records integrate with `perf list`, direct `perf stat`/`perf record` TLB event collection, and memory or frontend bottleneck metrics. Load and store DTLB events integrate with data-side memory translation analysis, while ITLB events integrate with frontend code-footprint and instruction-fetch bottleneck analysis.

The TLB flush events provide OS and context-management signals that can help explain translation churn not visible from page-walk events alone.

## Risks

Some event names are close in meaning but count different quantities. `WALK_ACTIVE` counts cycles with at least one active PMH, while `WALK_PENDING` counts outstanding walks each cycle. Treating them as equivalent can misstate latency or parallelism.

Page-size breakdowns must preserve their umasks. Confusing 4K, 2M/4M, and 1G walk-completed records would produce incorrect huge-page analysis.

The ITLB family lacks a 1G-specific completed-walk record in this file, unlike the load and store families. Metrics and documentation should not assume perfect symmetry across load, store, and instruction translation events.

## Test and Build Signals

Useful validation signals include:

- `jq empty sources/linux/tools/perf/pmu-events/arch/x86/rocketlake/virtual-memory.json` succeeds.
- The file contains 22 records: seven `DTLB_LOAD_MISSES`, seven `DTLB_STORE_MISSES`, six `ITLB_MISSES`, and two `TLB_FLUSH`.
- `WALK_ACTIVE` records preserve `CounterMask: 1`.
- Representative aliases should be generated: `DTLB_LOAD_MISSES.WALK_COMPLETED_4K`, `DTLB_STORE_MISSES.STLB_HIT`, `ITLB_MISSES.WALK_PENDING`, and `TLB_FLUSH.STLB_ANY`.
