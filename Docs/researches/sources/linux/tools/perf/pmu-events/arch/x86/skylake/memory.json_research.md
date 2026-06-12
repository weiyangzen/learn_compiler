# Research: sources/linux/tools/perf/pmu-events/arch/x86/skylake/memory.json

## Purpose

This file defines Skylake memory-latency, L3-miss, offcore-response, and hardware transactional memory PMU events for perf. It complements `cache.json` by emphasizing L3 miss service, PEBS load-latency sampling, HLE/RTM transaction status, and transactional abort causes.

## Important APIs/data structures

The file is a JSON array of 131 event records. Standard fields include `EventName`, `EventCode`, `UMask`, `Counter`, descriptions, and `SampleAfterValue`. Several records add `CounterMask` for cycle-threshold events, `PEBS` and `Data_LA` for precise data-address sampling, `MSRIndex`/`MSRValue` for load latency or offcore-response filters, and `Errata` for hardware caveats.

Major families are `CYCLE_ACTIVITY` L3-miss cycles/stalls, `HLE_RETIRED`, `MACHINE_CLEARS`, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*`, `OFFCORE_REQUESTS`, `OFFCORE_REQUESTS_OUTSTANDING`, `OFFCORE_RESPONSE.*` L3-miss/local-DRAM variants, `RTM_RETIRED`, `TX_EXEC`, and `TX_MEM`.

## Control flow

There is no executable flow. Perf reads each event object as an alias-to-encoding rule. For PEBS load-latency events, perf must program event `0xcd` plus `MSRIndex` `0x3F6` with the latency threshold in `MSRValue`. For offcore events, perf programs the event selector plus the offcore response MSR filter encoded by `MSRValue`.

## Dependencies

The file depends on Skylake PMU support for PEBS, data linear-address capture, offcore response filtering, and TSX/HLE/RTM event classes. It also depends on the broader perf PMU event schema and shares naming conventions with `cache.json` for offcore request and response aliases.

## Integration points

These aliases are used by direct perf event selection and by memory-bound top-down metrics. They map naturally to `metricgroups.json` groups such as `Mem`, `MemoryBound`, `MemoryLat`, `MemoryBW`, `MemOffcore`, `Offcore`, `DataSharing`, `Snoop`, `LockCont`, and several `tma_memory_*` groups.

## Risks

PEBS load-latency events count randomly selected loads above thresholds, and the descriptions warn that reported latency may exceed pure memory latency. Metrics must not interpret them as exhaustive load counts. Offcore filters are dense and error-prone because request type, L3 result, local DRAM supplier, and snoop status are all encoded in `MSRValue`. `MACHINE_CLEARS.MEMORY_ORDERING` carries erratum `SKL089`; consumers should preserve this caveat. TSX/HLE counters may be workload- and platform-feature dependent.

## Test/build signals

Static validation should parse the JSON and check that PEBS load-latency records have `Data_LA`, `MSRIndex`, `MSRValue`, and `PEBS`. Perf event generation and `perf list` alias visibility are the main build/runtime signals. Representative smoke tests should include one `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*`, one L3-miss offcore response, and one HLE/RTM event on hardware where those features are available.
