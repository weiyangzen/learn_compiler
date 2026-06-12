# Research: sources/linux/tools/perf/pmu-events/arch/x86/haswellx/memory.json

## Purpose

`memory.json` defines Haswell-X core PMU events for transactional memory, memory ordering clears, retired load latency thresholds, split or misaligned memory references, and offcore LLC-miss response categories. It supports direct profiling of TSX/HLE/RTM behavior, load-latency sampling, remote/local memory access, RFO and prefetch behavior, and memory-ordering pipeline disruptions.

## Important APIs and Data Structures

- The file is a JSON array of 67 event objects.
- Standard fields include `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, `PublicDescription`, and `SampleAfterValue`.
- Semantic and programming fields include `PEBS`, `Data_LA`, `MSRIndex`, `MSRValue`, and `Errata`.
- Major event families are `HLE_RETIRED`, `RTM_RETIRED`, `TX_EXEC`, `TX_MEM`, `MEM_TRANS_RETIRED`, `MISALIGN_MEM_REF`, `MACHINE_CLEARS`, and `OFFCORE_RESPONSE`.
- `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` events use counter 3, PEBS/data linear address support, and latency-threshold MSR programming through `MSRIndex` `0x3F6` with threshold-specific `MSRValue` values.
- `OFFCORE_RESPONSE.*` records use offcore response MSRs `0x1a6,0x1a7` and large filter values to classify LLC misses by request type and response source, such as local DRAM, remote DRAM, remote HITM, remote hit-forward, any response, demand reads, RFOs, and prefetches.

## Control Flow

This file is a declarative hardware event catalog. During the perf build, each JSON object becomes an event table entry. At runtime, perf resolves an event name, programs the event selector and umask, applies optional PEBS or data-address sampling behavior, and programs any required offcore or latency-threshold MSR before counting or sampling.

The diagnostic flow supported by the data starts with broad symptoms such as LLC miss traffic, TSX aborts, or high load latency. Users can then drill into request type, locality, remote HITM sharing, HLE/RTM abort category, transaction execution condition, split references, and memory-ordering machine clears. Load-latency thresholds form a bucketed view where higher threshold events should be increasingly selective.

## Dependencies

The definitions depend on Haswell-X PMU encodings, TSX/HLE/RTM support, offcore response MSR support, PEBS support, data linear address sampling, and perf's ability to program extra MSR state for offcore and latency-threshold events. Derived metrics in `hsx-metrics.json` depend on these event names for NUMA locality, remote cache behavior, lock contention, load latency, memory-level parallelism, split loads/stores, and memory-bound top-down categories.

## Integration Points

These events integrate with direct `perf stat` and `perf record` workflows and with Haswell-X derived metrics. Offcore response events are key inputs for memory latency, memory bandwidth attribution, remote memory, remote cache, false sharing, contested access, and RFO-related diagnostics. Transactional memory events integrate with TSX tuning workflows, while `MEM_TRANS_RETIRED` PEBS events support sampled attribution of high-latency loads.

## Risks

MSR-backed events are more fragile than simple counters because a wrong `MSRIndex` or `MSRValue` silently changes the measured request class. Offcore filters are dense bitmasks and easy to corrupt during edits. TSX events may be unavailable or uninformative when TSX is disabled by firmware or microcode. Errata annotations on load-latency and transactional abort events mean counts need cautious interpretation. PEBS/data-address sampling also depends on kernel and hardware support, and several events are constrained to specific counters.

## Test and Build Signals

Build validation should confirm JSON syntax and successful PMU table generation. Runtime checks should show `perf list` entries for `OFFCORE_RESPONSE.*`, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*`, `HLE_RETIRED.*`, `RTM_RETIRED.*`, `TX_MEM.*`, and `MISALIGN_MEM_REF.*`. Representative `perf stat` runs should resolve an offcore local-DRAM event, a remote/HITM event, a TSX start/abort event on TSX-capable systems, and a load-latency threshold event. Sampling validation should verify PEBS/data-address collection for `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` where supported, and memory-latency microbenchmarks should show lower counts as thresholds increase.
