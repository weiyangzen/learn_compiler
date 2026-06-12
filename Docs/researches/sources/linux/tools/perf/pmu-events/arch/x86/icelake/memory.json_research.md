# Research: sources/linux/tools/perf/pmu-events/arch/x86/icelake/memory.json

## Purpose

This file defines Ice Lake client PMU events for memory behavior. It contains 60 event records spanning L3 miss cycles and stalls, HLE and RTM transaction retirement, memory-ordering machine clears, PEBS load-latency thresholds, offcore response (`OCR`) demand code/data/RFO events, and TSX transaction abort reasons.

## Important APIs/Data Structures

The top-level data structure is a JSON array of event records. Common keys are `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, `PublicDescription`, and `SampleAfterValue`. Specialized keys include `CounterMask` for cycle-activity thresholds, `Data_LA` for load-latency data address support, and `MSRIndex`/`MSRValue` for PEBS load-latency and offcore response configuration.

Major event families include `CYCLE_ACTIVITY.*L3_MISS`, `HLE_RETIRED.*`, `MACHINE_CLEARS.MEMORY_ORDERING`, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*`, `OCR.DEMAND_CODE_RD.*`, `OCR.DEMAND_DATA_RD.*`, `OCR.DEMAND_RFO.*`, `RTM_RETIRED.*`, `TX_EXEC.*`, and `TX_MEM.*`. Offcore events commonly use `EventCode` `0xB7, 0xBB` with `MSRIndex` `0x1a6,0x1a7` and request-specific `MSRValue` filters.

## Control Flow

Perf consumes these records by mapping a selected event name to the specified PMU encoding. For offcore and load-latency events, the setup path must also program the listed MSR selector values. For transaction and abort events, the records expose distinct umasks under shared event codes. The JSON has no executable branches; the runtime behavior comes from perf's parser, encoder, event scheduler, and hardware PMU.

## Dependencies

The file depends on Ice Lake PMU encodings for core counters, PEBS load-latency MSR `0x3F6`, and offcore response MSRs `0x1a6`/`0x1a7`. It is also a dependency of metrics in `icl-metrics.json`, especially memory-bound, memory-latency, memory-bandwidth, synchronization, and TSX metrics. Metric group names from `metricgroups.json` such as `Mem`, `MemoryBW`, `MemoryLat`, `MemoryTLB`, `Offcore`, `LockCont`, and TSX-related groups provide the reporting taxonomy around these events.

## Integration Points

These events integrate into `perf list`, `perf stat`, and `perf record` for memory bottleneck analysis. `Data_LA` load-latency events are relevant to sampled load attribution, while `OCR.*` events support offcore locality/source analysis. TSX and HLE/RTM records feed transaction diagnostics and formulas such as aborted cycles, transactional cycles, and elision/transaction cost metrics.

## Risks

The offcore response records are highly MSR-value-sensitive; incorrect `MSRValue` bits can count a different request or response class while retaining a plausible event name. Load-latency threshold events share `EventCode` and `UMask` and are distinguished by `MSRValue`; losing that selector collapses the threshold family. Transactional memory support is hardware and configuration dependent, so events may be unavailable or less useful on systems with TSX disabled. Counter limits and PEBS requirements can affect grouping with other events.

## Test/Build Signals

`jq` parses the file successfully as a 60-entry array. Build validation should include generated PMU tables and event-name lookup. Runtime smoke tests should cover one cycle-activity event, one `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` event, one `OCR.*` event, and one TSX/HLE event where hardware supports it. Metric smoke tests should include at least one memory-bound and one TSX metric from `icl-metrics.json`.
