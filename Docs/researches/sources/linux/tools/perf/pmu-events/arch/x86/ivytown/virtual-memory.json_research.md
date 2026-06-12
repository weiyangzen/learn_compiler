# Research: sources/linux/tools/perf/pmu-events/arch/x86/ivytown/virtual-memory.json

## Purpose

This file defines IvyTown core PMU events related to virtual memory translation. It covers data TLB load misses, data TLB store misses, instruction TLB misses, extended page table walk cycles, and TLB flush attempts.

## Important APIs/data structures

The file is a JSON array of 20 event descriptors. Important fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, and optional `PublicDescription`.

The event families are `DTLB_LOAD_MISSES`, `DTLB_STORE_MISSES`, `ITLB_MISSES`, `ITLB`, `EPT`, and `TLB_FLUSH`. Every entry is assigned to counters `0,1,2,3`. Unlike the uncore files in this group, these entries do not specify `Unit` or `PerPkg`, so they are core PMU events.

The `SampleAfterValue` fields distinguish common sampling defaults: many event-count style entries use values near `100003`, while walk-duration and EPT walk-cycle entries use values near `2000003`.

## Control flow

There is no direct code path in the file. Perf imports the descriptors into its architecture event database. When a user requests an event such as `DTLB_LOAD_MISSES.WALK_DURATION` or `ITLB_MISSES.STLB_HIT`, perf programs the core event select and unit mask and uses `SampleAfterValue` as default sampling guidance where applicable.

Several entries share event codes with different masks. For example, load DTLB events use event code `0x08` for miss-caused walks, completed walks, large-page walks, and walk duration, while store DTLB events use `0x49` with separate masks.

## Dependencies

The file depends on perf's core PMU JSON schema and IvyTown event encodings for DTLB, ITLB, EPT, and flush events. The EPT event is meaningful primarily for virtualization workloads using extended page tables. The flush events depend on OS behavior and may not correlate directly with user-space code unless the workload triggers mapping or context changes.

## Integration points

These events integrate with `perf list`, `perf stat`, and `perf record` for translation-cost profiling. They are also referenced by topdown-style metric formulas, for example formulas that estimate DTLB load cost from `DTLB_LOAD_MISSES.STLB_HIT` and `DTLB_LOAD_MISSES.WALK_DURATION`, or frontend fetch latency from `ITLB_MISSES` events.

## Risks

Walk completion counts, miss-caused-walk counts, STLB hits, and walk-duration cycles are different units and should not be summed directly. Large-page walk entries only cover a subset of page sizes and may be zero for workloads dominated by 4 KiB pages.

The file contains aliases or near-overlapping semantics, such as `DEMAND_LD_WALK_COMPLETED` and `WALK_COMPLETED` sharing the same event code and mask. Consumers should avoid double-counting aliases in metric groups.

## Test/build signals

Validation should confirm that the JSON parses to 20 entries and every entry has `EventName`, `EventCode`, `UMask`, `Counter`, and `SampleAfterValue`. Perf build checks should preserve aliases without treating them as duplicate malformed records. Runtime signals include `perf list` exposing the DTLB, ITLB, EPT, and TLB flush names on IvyTown and representative `perf stat` runs showing walk-duration events under TLB-stressing workloads.
