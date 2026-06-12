# Research: sources/linux/tools/perf/pmu-events/arch/x86/skylake/virtual-memory.json

## Purpose

This JSON file defines Skylake client core PMU events for translation and TLB behavior. It covers data-load, data-store, and instruction-fetch TLB misses, page-walk activity and completion by page size, second-level TLB hits, EPT activity, and STLB flush attempts.

The file contains 28 event records. It supplies perf with symbolic names for diagnosing virtual-memory overhead, page-walk pressure, page-size effects, and TLB flush activity on Skylake systems.

## Important APIs/Data Structures

The top-level structure is a JSON array of event objects. Important fields include `EventName`, `EventCode`, `UMask`, `Counter`, `CounterMask`, `SampleAfterValue`, `BriefDescription`, and `PublicDescription`.

Major families are `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, `ITLB_MISSES.*`, `ITLB.ITLB_FLUSH`, `EPT.WALK_PENDING`, and `TLB_FLUSH.*`. Load miss events use code `0x08`, instruction miss events use code `0x85`, and several records vary `UMask` to distinguish 4K, 2M/4M, 1G, all-page, STLB-hit, active-walk, and pending-walk cases. Most events are available on core counters `0,1,2,3`.

`CounterMask` appears on cycle-style events such as active page-walk and EPT walk pending records. `SampleAfterValue` supplies default sampling periods for perf sampling workflows.

## Control Flow

The file is declarative. Build-time tooling parses the array and generates event tables. At runtime, a request such as `DTLB_LOAD_MISSES.WALK_COMPLETED_4K` resolves to event code `0x08`, the 4K completion mask, counter constraints, and sampling defaults.

The analysis flow implied by the event families is hierarchical: users can start with aggregate miss-causes-walk or walk-completed events, split by load/store/instruction fetch, then split completed walks by page size or separate misses that hit the STLB.

## Dependencies

These definitions depend on perf's x86 core PMU backend and its support for event codes, masks, counter masks, and sample-after values. They also depend on Skylake hardware semantics for the page miss handler, STLB, EPT page walks, and TLB flush classification.

Metrics in the Skylake metric file can reference virtual-memory pressure indirectly through memory and Topdown formulas. User-facing diagnosis also depends on sibling cache and pipeline event files to correlate TLB misses with stalls, instructions, and memory hierarchy behavior.

## Integration Points

The events integrate with `perf stat -e` for counts and cycle estimates, and with `perf record -e` for sampling page-walk or TLB-miss-heavy code. They provide follow-up events for Topdown memory-TLB metrics such as `tma_dtlb_load`, `tma_dtlb_store`, code STLB metrics, and store STLB metrics.

Because all records are core PMU events, they integrate with normal per-thread, per-core, and system-wide perf collection modes rather than the uncore PMU routing used by the other Skylake files in this work item.

## Risks

Several event names are easy to confuse. `WALK_ACTIVE` and `WALK_PENDING` are cycle/activity style records, while `WALK_COMPLETED_*` counts completed walks; interpreting them as interchangeable can produce incorrect page-walk latency or rate conclusions. The descriptions note that EPT page-walk duration is excluded from some Skylake PMH load/code walk events, which matters for virtualized workloads.

Another risk is page-size over-attribution. A workload can produce STLB hits, completed walks, and flushes at the same time, but these events count different stages. Short sampling intervals can also be noisy because TLB misses and flushes may be bursty.

## Test/Build Signals

Source validation is successful JSON parsing and a 28-record array using the expected translation-event fields. Build validation is successful perf pmu-events generation with accepted event names, `CounterMask` fields, and sample-after metadata.

Runtime smoke tests on matching Skylake hardware include `perf stat -e DTLB_LOAD_MISSES.MISS_CAUSES_A_WALK,DTLB_LOAD_MISSES.STLB_HIT`, `perf stat -e ITLB_MISSES.WALK_COMPLETED,ITLB_MISSES.STLB_HIT`, and `perf stat -e TLB_FLUSH.STLB_ANY`. A useful workload signal is that page-walk events rise under randomized large working sets and drop when huge pages or better locality reduce translation pressure.
