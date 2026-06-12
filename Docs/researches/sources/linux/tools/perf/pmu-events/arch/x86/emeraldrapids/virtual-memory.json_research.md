# Research: sources/linux/tools/perf/pmu-events/arch/x86/emeraldrapids/virtual-memory.json

## Purpose

`virtual-memory.json` defines 20 Emerald Rapids core PMU aliases for data and instruction TLB behavior. The events cover DTLB load misses, DTLB store misses, ITLB misses, STLB hits, page-walk activity, completed page walks, outstanding walks, and page-size-specific walk completions.

## Important APIs/data structures

The file is a JSON array of core PMU event objects. Observed fields are `BriefDescription`, `PublicDescription`, `EventName`, `EventCode`, `UMask`, `Counter`, `CounterMask`, and `SampleAfterValue`.

Important event families are:

- `DTLB_LOAD_MISSES.*` using `EventCode: 0x12` for load-side translation misses.
- `DTLB_STORE_MISSES.*` using `EventCode: 0x13` for store-side translation misses.
- `ITLB_MISSES.*` using `EventCode: 0x11` for instruction-fetch translation misses.
- `.STLB_HIT` aliases for misses in the first-level TLB that hit the second-level TLB.
- `.WALK_ACTIVE`, `.WALK_PENDING`, and `.WALK_COMPLETED*` aliases for PMH page-walk activity and completed page walks by page size.

`CounterMask: 1` appears on the `.WALK_ACTIVE` aliases, making those cycle-style events that count cycles where at least one matching page walk is active. `SampleAfterValue: 100003` supplies default sampling periods for the aliases.

## Control flow

There is no in-file control flow. Perf loads the table, generates aliases, and maps user-selected names to raw event codes and masks. The event variants share base event codes per translation domain and use different `UMask` values to distinguish STLB hits, active walks, pending walks, and completed walks for 4K, 2M/4M, 1G, or all page sizes.

## Dependencies

This file depends on perf's event schema, Emerald Rapids core PMU model matching, and the hardware definitions for DTLB, ITLB, STLB, and page miss handler events. It has no `Unit` field because these are core PMU events rather than named uncore PMU-unit events.

## Integration points

The aliases integrate with perf's core PMU event table and are used directly by `perf stat`, `perf record`, and any metrics that need translation-miss or page-walk signals. They complement Emerald Rapids cache and memory files by explaining address-translation pressure rather than data-cache or memory-controller traffic.

## Risks

The `.WALK_ACTIVE` and `.WALK_PENDING` aliases use the same masks as pending-walk style signals but have different interpretations; mixing cycles and occurrence counts can produce incorrect rates. Page-walk completion events can end with or without a fault, so they are not equivalent to successful translations. Page-size-specific aliases must be aggregated carefully because `WALK_COMPLETED` already covers all page sizes. Default sampling periods may be reasonable for general use but not for all workloads.

## Test/build signals

Structural validation should parse the JSON and confirm 20 event objects with the three base event codes `0x11`, `0x12`, and `0x13`. Build validation is successful perf event-table generation. Runtime validation can check `perf list` for `DTLB_LOAD_MISSES.*`, `DTLB_STORE_MISSES.*`, and `ITLB_MISSES.*`, then run representative `perf stat` commands on Emerald Rapids hardware with workloads that exercise data accesses, stores, and instruction-cache/TLB pressure.
