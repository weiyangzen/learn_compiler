# Research: sources/linux/tools/perf/pmu-events/arch/x86/clearwaterforest/memory.json

## Purpose

`memory.json` defines two Clearwater Forest memory PMU aliases for offcore demand requests that miss the L3 cache. It focuses on demand data reads and demand read-for-ownership traffic that are not supplied by the L3.

## Important APIs/data structures

The top-level structure is a JSON array with two event objects. Both records use `EventName`, `EventCode`, `UMask`, `Counter`, `MSRIndex`, `MSRValue`, `SampleAfterValue`, `BriefDescription`, and `PublicDescription`.

The entries are `OCR.DEMAND_DATA_RD.L3_MISS` and `OCR.DEMAND_RFO.L3_MISS`. Both use `EventCode: 0xB7`, `UMask: 0x1`, counters `0,1,2,3,4,5,6,7`, and offcore response filter MSRs `0x1a6,0x1a7`. The data-read filter uses `MSRValue: 0x33FBFC00001`, while the RFO/prefetch-for-ownership filter uses `MSRValue: 0x33FBFC00002`.

## Control flow

There is no executable control flow in the JSON. Perf's event-generation path records each alias and its required offcore response filter. At runtime, selecting one of these aliases programs the core PMU event plus the specified MSR filter so the same event selector can distinguish demand data reads from RFO ownership requests.

## Dependencies

The file depends on perf's event schema, Clearwater Forest model selection, and support for OCR/offcore response MSR programming. It relies on hardware-defined meanings for event code `0xB7`, umask `0x1`, and the filter values in MSRs `0x1a6,0x1a7`.

## Integration points

The events integrate with the generated x86 PMU event map and with the auxiliary MSR programming path used by perf for offcore response events. They complement `cache.json`, which also defines OCR aliases for any-response request classes, by narrowing the memory category to L3 miss outcomes.

## Risks

Offcore filters are dense bitfields, so a single wrong bit in `MSRValue` can count a different memory response class while appearing syntactically valid. The two aliases differ only in filter value and request type, making copy/paste mistakes possible. Users can misinterpret L3 misses if they ignore prefetch, ownership, memory hierarchy, or multiplexing behavior. Collection with other MSR-filtered OCR events may conflict if perf cannot program all requested filters simultaneously.

## Test/build signals

The file should parse as a two-object JSON array and preserve the two `OCR.*.L3_MISS` aliases. Perf build validation should accept the `MSRIndex`/`MSRValue` fields. Runtime smoke testing on Clearwater Forest hardware should verify `perf list` exposes both aliases and `perf stat -e OCR.DEMAND_DATA_RD.L3_MISS,OCR.DEMAND_RFO.L3_MISS` can resolve and open them.
