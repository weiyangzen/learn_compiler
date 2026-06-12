# Research: sources/linux/tools/perf/pmu-events/arch/x86/rocketlake/memory.json

## Purpose

`memory.json` defines Rocket Lake PMU events for memory latency, L3-miss stalls, DRAM/offcore responses, transactional memory, HLE/RTM retirement, and memory-ordering machine clears. It complements `cache.json` by focusing on memory-bound and transaction-related behavior rather than cache-hit source breakdown alone.

## Important APIs/Data Structures

The file is a JSON array of 60 event descriptor objects. Important fields include `EventName`, `BriefDescription`, optional `PublicDescription`, `EventCode`, `UMask`, `Counter`, `CounterMask`, `MSRIndex`, `MSRValue`, `Data_LA`, and `SampleAfterValue`.

Major event families are:

- `CYCLE_ACTIVITY`: cycles and stalls while L3-miss demand loads are outstanding.
- `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*`: randomly selected retired loads above latency thresholds from 4 through 512 cycles, using `MSRIndex: 0x3F6` and `Data_LA: 1`.
- `OCR.*`: offcore responses for demand code reads, demand data reads, RFOs, prefetches, miscellaneous traffic, and streaming writes that miss L3 or are supplied by DRAM/local DRAM.
- `OFFCORE_REQUESTS.*` and `OFFCORE_REQUESTS_OUTSTANDING.*`: L3-miss demand data read requests and cycles with outstanding L3-miss demand data reads.
- `HLE_RETIRED`, `RTM_RETIRED`, `TX_EXEC`, and `TX_MEM`: transactional memory starts, commits, abort causes, and HLE elision-buffer conditions.
- `MACHINE_CLEARS.MEMORY_ORDERING`: machine clears due to memory-ordering conflicts.

The offcore response records use `MSRIndex: 0x1a6,0x1a7` with event-specific filters. The latency threshold records use `MSRIndex: 0x3F6` and data linear address sampling support.

## Control Flow

The JSON has no executable control flow. Perf consumes it as metadata:

1. Rocket Lake PMU event generation loads the memory event descriptors.
2. A selected event name resolves to raw event code, mask, counter constraints, optional threshold, data-address sampling metadata, and any required MSR filter.
3. The kernel PMU driver programs the core PMU and associated MSR filters.
4. Counts and samples are reported directly or folded into memory-bound, latency, DRAM, and transaction metrics.

Offcore and memory-latency records require additional MSR programming beyond the base event code and unit mask.

## Dependencies

This file depends on the perf PMU JSON schema, Rocket Lake memory and transactional PMU encodings, x86 offcore-response MSR support, and PEBS/data-address support for latency events with `Data_LA: 1`.

It also depends on hardware support for TSX/HLE/RTM-related events. If transactional memory is disabled or unavailable on a platform, those events may list but provide limited or no useful runtime signal.

## Integration Points

The events integrate with `perf list`, `perf stat`, `perf record`, memory latency profiling, offcore response analysis, and top-down memory-bound metrics. `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` events are especially relevant to sampled latency analysis with data addresses.

`OCR.*` records connect to offcore DRAM and L3-miss diagnosis, while transaction families connect to synchronization, lock elision, and abort-cause analysis. `CYCLE_ACTIVITY.*` and `OFFCORE_REQUESTS_OUTSTANDING.*` provide cycle-based stall and occupancy inputs for metric formulas.

## Risks

Offcore response `MSRValue` correctness is critical. DRAM, local DRAM, L3 miss, request type, and prefetch filters are all encoded in the MSR value; a wrong bit pattern can silently report the wrong memory source.

Latency threshold events rely on `MSRIndex: 0x3F6`, random load selection, and `Data_LA`. Consumers must not interpret them as all-load counts, and sampling workflows need compatible hardware support.

Transactional events can be misleading if TSX is unavailable, disabled, or affected by platform policy. Metrics should handle zero or unsupported counts without treating them as proof that transactions are absent from the workload.

## Test/Build Signals

Useful validation includes `jq .`, successful perf PMU event table generation, and `perf list` showing representative `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*`, `OCR.*.DRAM`, `OCR.*.L3_MISS`, `HLE_RETIRED.*`, `RTM_RETIRED.*`, and `TX_MEM.*` names. Runtime testing on Rocket Lake should exercise memory-latency sampling, DRAM-bound workloads, L3-miss-heavy workloads, and transactional code paths when TSX is available.
