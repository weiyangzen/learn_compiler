# Research: sources/linux/tools/perf/pmu-events/arch/x86/snowridgex/memory.json

## Purpose

This file defines Snow Ridge X memory-related perf PMU event metadata. It is a JSON array of 60 event records consumed as data by perf's pmu-events infrastructure, not executable code. The table focuses on memory ordering clears, page-split misaligned references, and offcore response (`OCR.*`) memory transactions for code reads, demand data reads, RFOs, writebacks, hardware prefetches, streaming writes, uncached accesses, and broad read-to-core groupings.

The dominant purpose is to map stable event names such as `OCR.DEMAND_DATA_AND_L1PF_RD.L3_MISS` to the low-level event selector fields perf needs to program counters on this x86 CPU family.

## Important APIs/Data Structures

The top-level structure is a JSON array. Each object is an event descriptor with string-valued fields. The common fields are:

- `EventName`: symbolic perf event name exposed to users.
- `BriefDescription`: short user-facing description.
- `PublicDescription`: longer description; present on most records.
- `EventCode`: raw PMU event select value, such as `0XB7`, `0x13`, or `0xc3`.
- `UMask`: unit mask when needed.
- `Counter`: eligible counter list, here generally `0,1,2,3`.
- `SampleAfterValue`: default sampling period.

Memory-specific records mostly use offcore response programming:

- `MSRIndex`: offcore MSR selector, usually `0x1a6,0x1a7`.
- `MSRValue`: offcore response filter value.

Other important flags are:

- `PEBS`: set to `1` for the two `MISALIGN_MEM_REF.*_PAGE_SPLIT` records.
- `Deprecated`: set to `1` for four legacy `OCR.DEMAND_DATA_RD.*` aliases.

The file has 57 `OCR` records, one `MACHINE_CLEARS` record, and two `MISALIGN_MEM_REF` records. Of the 60 total records, 57 carry `MSRIndex`/`MSRValue`, two are PEBS-capable, and four are deprecated.

## Control Flow

There is no local control flow because this is declarative data. The implied runtime flow is:

1. perf loads the Snow Ridge X pmu-events table.
2. A user or tool selects an event by `EventName`.
3. perf resolves the descriptor fields into event select, unit mask, counter constraints, sample period, PEBS capability, and offcore MSR programming.
4. For `OCR.*` events, perf must program the offcore response MSR(s) named by `MSRIndex` with the event's `MSRValue` in addition to the `0XB7` event code and `0x1` unit mask.
5. Deprecated descriptors remain available as compatibility names but point users toward newer event names in their descriptions.

## Dependencies

This file depends on perf's generic pmu-events JSON schema and the x86 PMU implementation understanding the field names listed above. It also depends on Snow Ridge X hardware semantics for event codes, unit masks, offcore response filter encodings, PEBS availability, and counter eligibility.

The offcore events depend on model-specific registers `0x1a6` and `0x1a7`. Most records use both MSRs, while non-OCR records avoid MSR programming.

## Integration Points

The event names integrate with `perf list`, `perf stat`, and `perf record` as architecture-specific aliases. The `Counter` field constrains scheduling to general-purpose counters 0 through 3. The `SampleAfterValue` field supplies default sample periods such as `100003`, `20003`, or `200003`.

The deprecated `OCR.DEMAND_DATA_RD.*` names integrate as backward-compatible aliases for `OCR.DEMAND_DATA_AND_L1PF_RD.*`. The `_LOCAL` variants, such as `L3_MISS_LOCAL` and `LOCAL_DRAM`, share the same descriptions and MSR values as their non-local counterparts in this file, so consumers should treat the descriptor text and encoded values as the authoritative data.

## Risks

The main risk is incorrect offcore response programming: a typo in `MSRValue`, `MSRIndex`, `EventCode`, or `UMask` can silently count a different hardware condition. The file uses uppercase `0XB7` consistently for OCR event codes, so consumers must accept normal JSON strings rather than assuming lowercase hex formatting.

Deprecated aliases can confuse higher-level tooling if both old and new names are displayed without deprecation handling. Several `_LOCAL` variants have the same description and filter value as non-local variants, which may be intentional for this CPU table but should be treated carefully when comparing against vendor documentation. PEBS is only marked on the two misaligned page-split events; assuming PEBS support for OCR events would be wrong from this file.

## Test/Build Signals

Useful validation signals for this file are JSON parse success, pmu-events table generation success, and `perf list` showing the Snow Ridge X memory events. Schema checks should confirm that all records have `EventName`, `BriefDescription`, `Counter`, and `SampleAfterValue`; that all 57 `OCR.*` records include `EventCode`, `UMask`, `MSRIndex`, and `MSRValue`; and that the four deprecated records retain `Deprecated: "1"`.

Runtime signals would include `perf stat` or `perf record` accepting representative events such as `MISALIGN_MEM_REF.LOAD_PAGE_SPLIT`, `OCR.DEMAND_RFO.L3_MISS`, and `OCR.READS_TO_CORE.DRAM` on matching hardware or under whatever event-table validation harness the build uses.
