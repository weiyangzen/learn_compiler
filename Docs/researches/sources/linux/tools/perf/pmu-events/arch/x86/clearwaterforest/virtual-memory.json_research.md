# Research: sources/linux/tools/perf/pmu-events/arch/x86/clearwaterforest/virtual-memory.json

## Purpose

`virtual-memory.json` defines three Clearwater Forest core PMU aliases for completed page walks caused by load DTLB misses, store DTLB misses, and instruction TLB misses. It is the model's compact translation-miss event table for all-page-size completed walks.

## Important APIs/data structures

The file is a JSON array with three event objects. Each object uses `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, and `PublicDescription`. All three entries use counters `0,1,2,3,4,5,6,7`, `UMask: 0xe`, and `SampleAfterValue: 1000003`.

The event names are `DTLB_LOAD_MISSES.WALK_COMPLETED` with `EventCode: 0x08`, `DTLB_STORE_MISSES.WALK_COMPLETED` with `EventCode: 0x49`, and `ITLB_MISSES.WALK_COMPLETED` with `EventCode: 0x85`. The descriptions state that these count completed walks to any page size and include walks that page fault.

## Control flow

There is no executable control flow. Perf parses the three records during event-map generation and later resolves the requested alias to the corresponding event code and shared umask. Separate objects encode the load, store, and instruction-fetch cases.

## Dependencies

The file depends on perf's PMU event JSON schema, Clearwater Forest model selection, and hardware definitions for DTLB load misses, DTLB store misses, ITLB misses, and page-walk completion semantics. It also depends on perf's support for `SampleAfterValue` defaults.

## Integration points

The aliases integrate with perf's generated x86 event tables and appear in virtual-memory event discovery for Clearwater Forest. They complement `cache.json` and `memory.json` by separating address-translation misses from data-cache and offcore-response behavior.

## Risks

The table only covers all-page-size completed walks, so users looking for active, pending, STLB-hit, or page-size-specific breakdowns will not find them here. Because the entries include page walks that fault, counts may not map directly to successful memory accesses. The shared umask makes the event-code distinction critical; a wrong code would shift the alias between load, store, and instruction paths.

## Test/build signals

The file should parse as a three-object JSON array and preserve exactly the load, store, and instruction `WALK_COMPLETED` aliases. Perf build validation should generate Clearwater Forest event tables without schema errors. Runtime smoke testing on matching hardware should confirm the three aliases are listed and accepted by `perf stat -e`.
