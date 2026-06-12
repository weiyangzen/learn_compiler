# Research: sources/linux/tools/perf/pmu-events/arch/x86/sapphirerapids/memory.json

## Purpose
This JSON file defines Sapphire Rapids PMU events for memory stalls, load latency sampling thresholds, offcore DRAM and remote-memory responses, L3-miss demand data reads, and RTM/TSX memory abort behavior. It gives perf the named events needed to analyze memory latency, memory bandwidth pressure, remote access, and transactional-memory failure modes.

## Important APIs/data structures
The file is a JSON array of 55 event objects. Shared fields include `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, `PublicDescription`, and `SampleAfterValue`. Some events add `CounterMask`, `Data_LA`, `MSRIndex`, or `MSRValue`, especially for latency and offcore response events.

Important families include `CYCLE_ACTIVITY.STALLS_L3_MISS`, `MEMORY_ACTIVITY.*`, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*`, `MEM_TRANS_RETIRED.STORE_SAMPLE`, `OCR.*.DRAM`, `OCR.*.L3_MISS`, local/remote/SNC DRAM variants, `OFFCORE_REQUESTS.L3_MISS_DEMAND_DATA_RD`, `OFFCORE_REQUESTS_OUTSTANDING.L3_MISS_DEMAND_DATA_RD`, `RTM_RETIRED.*`, and `TX_MEM.*`.

## Control flow
There is no executable control flow. Perf's pmu-events build converts the array into generated event metadata. At runtime, selecting a memory event programs the core PMU, and for OCR/offcore events perf also applies the model-specific response filter values encoded by `MSRIndex` and `MSRValue`.

## Dependencies
The file depends on Sapphire Rapids memory hierarchy semantics, offcore response filter definitions, transaction abort encodings, and perf support for data linear-address sampling hints represented by `Data_LA`. Counter-mask events depend on correct interpretation of cycle qualification thresholds.

## Integration points
These events integrate with cache events in `cache.json` for full memory hierarchy analysis and with pipeline stall events in `pipeline.json` for top-down memory-bound attribution. Metric groups named in `metricgroups.json`, such as `Mem`, `MemoryBound`, `MemoryBW`, `MemoryLat`, `MemOffcore`, `tma_dram_bound_group`, `tma_mem_bandwidth_group`, and `tma_mem_latency_group`, are natural consumers.

## Risks
Offcore events are vulnerable to filter mistakes because the same event code can represent very different response classes depending on `MSRValue`. Latency threshold events are cumulative thresholds, so users must avoid treating them as disjoint buckets unless formulas explicitly subtract adjacent thresholds. RTM/TSX events may be unavailable or workload-dependent on systems with transactional memory disabled.

## Test/build signals
Validation should include successful JSON parse and generated perf table compilation. Runtime smoke tests can check `perf list` for `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_128`, `OCR.READS_TO_CORE.REMOTE_DRAM`, and `OFFCORE_REQUESTS.L3_MISS_DEMAND_DATA_RD`. Metric tests should verify all memory-bound expressions resolve their OCR/offcore event names and that offcore MSR programming is accepted on Sapphire Rapids hardware.
