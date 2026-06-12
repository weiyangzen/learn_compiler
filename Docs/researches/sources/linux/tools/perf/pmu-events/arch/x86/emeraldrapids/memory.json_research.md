# Research: sources/linux/tools/perf/pmu-events/arch/x86/emeraldrapids/memory.json

## Purpose

This file defines Emerald Rapids PMU events for memory behavior. It covers load-miss stall cycles, memory-ordering machine clears, sampled load latency thresholds, store sampling, offcore response classification, offcore outstanding demand reads, transactional memory retire events, and transactional abort causes.

The file contains 55 event descriptors. Its main families are `CYCLE_ACTIVITY`, `MACHINE_CLEARS`, `MEMORY_ACTIVITY`, `MEM_TRANS_RETIRED`, `OCR`, `OFFCORE_REQUESTS`, `OFFCORE_REQUESTS_OUTSTANDING`, `RTM_RETIRED`, and `TX_MEM`.

## Important APIs/Data Structures

Each array element is a raw perf event descriptor. Important fields are:

- `EventName`: event exposed to users and metrics, such as `MEMORY_ACTIVITY.STALLS_L3_MISS` or `OCR.READS_TO_CORE.REMOTE_DRAM`.
- `EventCode` and `UMask`: hardware event selector and unit mask. OCR entries use paired event codes `0x2A,0x2B`.
- `Counter`: allowed counter set. Some events use counters `0,1,2,3`; load-latency events use `1,2,3,4,5,6,7`; store sample is constrained to counter `0`.
- `CounterMask`: present on stall/cycle activity events to express thresholded cycle conditions.
- `Data_LA`: marks 10 memory transaction events as load-address/data-address sampling relevant.
- `MSRIndex` and `MSRValue`: present on 36 entries, including load-latency threshold selectors at MSR `0x3F6` and OCR offcore response selectors at MSRs `0x1a6,0x1a7`.
- `SampleAfterValue`: default sampling period, especially important for sampled load/store events.
- `BriefDescription` and optional `PublicDescription`: user-facing documentation and caveats.

Important groups include:

- Load miss stall/cycle events: `CYCLE_ACTIVITY.STALLS_L3_MISS` and `MEMORY_ACTIVITY.*`.
- Latency sampling events: `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` for thresholds from 4 through 1024 cycles.
- Store sampling event: `MEM_TRANS_RETIRED.STORE_SAMPLE`.
- Offcore response events: `OCR.DEMAND_CODE_RD.*`, `OCR.DEMAND_DATA_RD.*`, `OCR.DEMAND_RFO.*`, `OCR.READS_TO_CORE.*`, `OCR.STREAMING_WR.*`, `OCR.HWPF_L3.*`, and `OCR.WRITE_ESTIMATE.MEMORY`.
- Transactional memory events: `RTM_RETIRED.*` and `TX_MEM.*`.

## Control Flow

The file is declarative. Runtime flow is:

1. Perf chooses the Emerald Rapids memory event table for the CPU.
2. A named memory event is resolved to hardware selector fields.
3. For events with `MSRIndex` and `MSRValue`, perf programs the offcore-response or latency selector MSR as part of event setup.
4. Counter masks and counter constraints are applied when scheduling events.
5. Counts or PEBS-style samples are collected and then displayed directly or used by derived memory metrics.

The OCR events have an implicit two-part programming model: the event code pair selects offcore response machinery, while `MSRValue` selects request type and response source such as DRAM, local DRAM, remote DRAM, SNC DRAM, or L3 miss.

## Dependencies

These entries depend on Emerald Rapids PMU encodings for memory activity, offcore response, PEBS load latency, and transactional memory. The load-latency events depend on MSR `0x3F6`; OCR events depend on MSRs `0x1a6,0x1a7`.

They also depend on perf/kernel support for offcore response MSR programming, PEBS/data address sampling flags, counter constraints, and default sampling periods.

Several descriptions depend on platform topology concepts: local socket DRAM, remote socket DRAM, remote memory, and Sub NUMA Cluster mode. Interpreting those events correctly requires system topology to match the selected response filter.

## Integration Points

This file feeds direct memory profiling and many derived metrics in `emr-metrics.json`. Integration points include:

- `perf list` memory event discovery.
- `perf stat -e MEMORY_ACTIVITY.*`, `OCR.*`, or `OFFCORE_REQUESTS.*` for cache/memory traffic analysis.
- PEBS-style load latency and store sampling through `MEM_TRANS_RETIRED.*`.
- Topdown and summary metrics for memory bound, L1/L2/L3 bound, DRAM bound, memory bandwidth, memory latency, NUMA locality, lock contention, data sharing, and transactional abort behavior.

The OCR events are especially important for metrics that distinguish local DRAM, remote DRAM, SNC DRAM, L3 misses, and reads-to-core traffic.

## Risks

Offcore response events are sensitive to `MSRValue` correctness. A valid but wrong response filter can shift counts between local/remote, DRAM/L3-miss, code/data/RFO, or streaming-write categories.

Load-latency events count randomly selected loads above latency thresholds and note that reported latency may exceed pure memory latency. Treating them as exact latency histograms can mislead analysis.

Some events are tightly counter-constrained, especially `MEM_TRANS_RETIRED.STORE_SAMPLE` on counter `0` and load-latency events excluding counter `0`. Incorrect constraints can break sampling or scheduling.

Topology-sensitive OCR descriptions mention SNC mode. Metrics built from these events can be misleading if users compare systems with different SNC, socket, or memory-controller configurations.

Transactional memory events only have meaningful counts when RTM/transactional workloads are present and supported. Otherwise they may be zero without indicating a measurement failure.

## Test/Build Signals

Useful validation signals for this file are:

- JSON parses cleanly and perf pmu-events generation accepts all 55 entries.
- `perf list` exposes MEMORY_ACTIVITY, MEM_TRANS_RETIRED, OCR, OFFCORE, RTM, and TX_MEM names.
- Encoding tests verify `MSRIndex`/`MSRValue` combinations for load-latency and OCR events.
- Representative `perf stat` runs can collect stall, OCR, offcore outstanding, and transactional events without scheduler errors.
- PEBS/load-latency sampling tests confirm `Data_LA` events produce usable samples on Emerald Rapids hardware.
- Memory metrics in `emr-metrics.json` resolve these event names and produce plausible local/remote and bandwidth breakdowns.
