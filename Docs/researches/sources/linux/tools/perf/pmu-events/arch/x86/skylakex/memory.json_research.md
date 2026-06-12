# Research: sources/linux/tools/perf/pmu-events/arch/x86/skylakex/memory.json

## Purpose

`memory.json` is the SkylakeX PMU event catalog for memory latency, L3-miss demand-load activity, offcore response attribution, transactional-memory retirement/abort behavior, and memory-related machine clears. It gives perf named aliases for memory-bound and offcore analyses that would otherwise require raw offcore MSR filters and event encodings.

## Important APIs and Data Structures

The file is a JSON array of 115 event objects. The event definitions use common PMU fields plus several memory-specific qualifiers:

- `EventName` covers 2 `CYCLE_ACTIVITY.*` events, 8 `HLE_RETIRED.*` events, 1 `MACHINE_CLEARS.*` event, 8 `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` events, 1 `OFFCORE_REQUESTS.*` event, 3 `OFFCORE_REQUESTS_OUTSTANDING.*` events, 72 `OFFCORE_RESPONSE.*` events, 8 `RTM_RETIRED.*` events, 5 `TX_EXEC.*` events, and 7 `TX_MEM.*` events.
- `EventCode` and `UMask` provide the raw event selector. Offcore response events use `EventCode` `0xB7, 0xBB`, allowing programming through either offcore response MSR slot.
- `MSRIndex` and `MSRValue` are central here: the 8 `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` entries use latency threshold MSR `0x3F6`, and the 72 `OFFCORE_RESPONSE.*` entries use `0x1a6,0x1a7` filters.
- `Data_LA` marks load-latency events that support data linear-address sampling.
- `PEBS` marks precise transaction and load-latency events; there are 10 PEBS-tagged events in this file.
- `CounterMask` appears on cycle/outstanding predicates such as `CYCLE_ACTIVITY.CYCLES_L3_MISS`, `CYCLE_ACTIVITY.STALLS_L3_MISS`, and `OFFCORE_REQUESTS_OUTSTANDING.*`.
- `Errata` appears on `MACHINE_CLEARS.MEMORY_ORDERING` with `SKL089`.
- `SampleAfterValue`, `BriefDescription`, and `PublicDescription` drive sampling defaults and user-facing descriptions.

## Control Flow

The JSON is declarative, so control flow is in perf's loader and PMU programming path:

1. Perf selects the SkylakeX PMU event table and parses each memory event object.
2. Simple events program `EventCode` and `UMask` directly onto a programmable counter.
3. Load-latency aliases also program `MSRIndex` `0x3F6` with a latency threshold value before using the `MEM_TRANS_RETIRED` event.
4. Offcore response aliases program offcore response filter MSRs `0x1a6` or `0x1a7` with request/snoop/locality filters encoded by `MSRValue`.
5. Counts and PEBS samples are reported to users or consumed by memory-bound, latency, bandwidth, data-sharing, and transactional-memory metrics.

The 72 `OFFCORE_RESPONSE.*` names form a matrix over request type, L3 miss scope, response locality, and snoop outcome. This matrix is the main structural pattern in the file.

## Dependencies

The file depends on SkylakeX offcore response encodings, load-latency threshold semantics, TSX/HLE/RTM event availability, and the perf parser's support for comma-separated `EventCode` and `MSRIndex` alternatives. Correct behavior also depends on perf honoring `PEBS`, `Data_LA`, `CounterMask`, and model-specific errata metadata.

Metric expressions can depend on these aliases for memory latency (`MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*`), L3 miss pressure (`CYCLE_ACTIVITY.*L3_MISS`, `OFFCORE_REQUESTS*`), snoop/data-sharing analysis (`REMOTE_HITM`, `REMOTE_HIT_FORWARD`, `SNOOP_MISS_OR_NO_FWD`), and transactional-memory behavior (`HLE_RETIRED.*`, `RTM_RETIRED.*`, `TX_EXEC.*`, `TX_MEM.*`).

## Integration Points

The principal integration point is perf's x86 offcore machinery: offcore response events must reserve and configure one of the offcore response MSRs while also scheduling a programmable counter. The load-latency events integrate with PEBS and data address capture, making them relevant to `perf mem`-style analysis and precise sampling workflows. Transactional-memory events integrate with user-facing TSX/HLE diagnostics and with metrics that distinguish successful commits from abort causes.

This file also complements cache, virtual-memory, uncore-memory, and SkylakeX metric files by providing core-side signals for L3 misses, DRAM/locality attribution, and memory-order machine clears.

## Risks

Offcore events are high risk because their meaning is encoded mostly in long `MSRValue` filters. A single wrong bit can change request type, snoop class, or local/remote attribution while keeping the JSON syntactically valid. Comma-separated `EventCode` and `MSRIndex` values must stay aligned with perf's expectations for offcore response slots. Load-latency events are sampled and random-selected, and their public descriptions warn that reported latency can exceed pure memory latency. TSX/HLE events may be unavailable or disabled on some systems even if the CPU model matches. The `SKL089` erratum on `MACHINE_CLEARS.MEMORY_ORDERING` is a signal that users should treat that count with model-specific caution.

## Test and Build Signals

Validation should confirm valid JSON and 115 event objects. Structural checks should preserve 72 `OFFCORE_RESPONSE.*` aliases, 80 MSR-backed entries, 8 load-latency threshold events using `MSRIndex` `0x3F6`, and the `SKL089` erratum marker. Build-time pmu-events generation should accept the comma-separated offcore `EventCode`/`MSRIndex` fields. Runtime signals are that `perf list` exposes memory, offcore, RTM/HLE, and TX aliases on SkylakeX, and that precise load-latency events are available where PEBS and data address sampling are supported.
