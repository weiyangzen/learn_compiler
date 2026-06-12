# Research: sources/linux/tools/perf/pmu-events/arch/x86/amdzen4/memory.json

## Purpose

This file defines Zen 4 memory, load/store, and TLB PMU events for perf. It covers load/store dispatch, store-to-load forwarding, store commit cancellation, misaligned loads, data TLB misses by page size and L2 hit/miss outcome, instruction TLB fetch hits and misses, bad status, and TLB flushes.

## Important APIs/Data Structures

The file is a JSON array of core PMU event descriptors with `EventName`, `EventCode`, `UMask`, and `BriefDescription`. Important families include `ls_dispatch.*`, `ls_stlf`, `ls_st_commit_cancel2.*`, `ls_misal_loads.*`, `ls_l1_d_tlb_miss.*`, `bp_l1_tlb_fetch_hit.*`, `bp_l1_tlb_miss_l2_tlb_hit`, `bp_l1_tlb_miss_l2_tlb_miss.*`, and `ls_tlb_flush`.

## Control Flow

Perf parses these JSON descriptors during event table generation. When users select an alias, perf resolves the event code and mask and programs the Zen 4 core PMU counter for the matching memory or TLB behavior.

## Dependencies

The file depends on AMD Zen 4 load/store and TLB PMU definitions. Recommended metrics use these events for L1 and L2 DTLB misses, L1 and L2 ITLB misses, and TLB flush counts.

## Integration Points

This file integrates with Zen 4 cache and core event files. It provides TLB and load/store diagnostics that complement cache-fill source metrics and pipeline backend-memory attribution.

## Risks

Some instruction-side TLB events use the `bp_` prefix because they are tied to branch-predict/fetch hardware, while data-side TLB events use `ls_`; metrics must reference the correct side. Page-size subevents and aggregate `.all` masks must stay aligned to prevent double counting or undercounting.

## Test/Build Signals

Signals include JSON parse success, generated pmu-events output, `perf list` visibility, and runtime workloads that stress 4K, 2M, 1G, coalesced-page, DTLB, ITLB, misaligned-load, and store-forwarding cases on Zen 4.
