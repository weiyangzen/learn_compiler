# Research: sources/linux/tools/perf/pmu-events/arch/x86/icelakex/memory.json

## Purpose

This file defines Ice Lake Xeon memory-related raw PMU event aliases for perf. It is a JSON array of 64 event records covering L3-miss stalls, memory-ordering machine clears, sampled retired load latency thresholds, offcore response classification events, offcore outstanding request counts, and transactional-memory abort/commit/start events.

These event aliases provide the raw data used directly by perf users and indirectly by derived metrics in `icx-metrics.json`.

## Important APIs and Data Structures

Each array element is an event alias object. Important fields include:

- `EventName`: the perf-visible alias, such as `CYCLE_ACTIVITY.STALLS_L3_MISS`, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_128`, `OCR.DEMAND_DATA_RD.REMOTE_DRAM`, or `TX_MEM.ABORT_CONFLICT`.
- `EventCode` and `UMask`: the architectural or model-specific event selector values.
- `Counter`: the programmable counters on which the event can be scheduled.
- `CounterMask`: optional counter-mask qualification, used by `CYCLE_ACTIVITY.STALLS_L3_MISS`.
- `SampleAfterValue`: default sampling period metadata.
- `BriefDescription` and `PublicDescription`: user-facing descriptions.
- `MSRIndex` and `MSRValue`: offcore response filter programming for `OCR.*` events and latency-threshold setup for `MEM_TRANS_RETIRED.*` events.
- `Data_LA`: marks the load-latency sampling events; 8 entries use it.
- `Deprecated`: marks a deprecated alias; 1 entry has this field.

The `OCR.*` aliases are the largest family in this file, with 38 entries. They use combined `EventCode` values `0xB7, 0xBB` plus offcore response MSR programming to classify demand code reads, demand data reads, RFOs, hardware/software prefetches, reads to core, streaming writes, and other requests by DRAM, local DRAM, remote DRAM, SNC DRAM, or L3-miss-local outcomes.

## Control Flow

The file has no executable branches. Its runtime behavior is table-driven:

1. Perf loads the Ice Lake Xeon event table and registers each `EventName`.
2. When an alias is requested, perf programs the event selector from `EventCode` and `UMask`.
3. For aliases with `MSRIndex` and `MSRValue`, perf also programs the model-specific filter registers.
4. Counter constraints from `Counter` and optional `CounterMask` influence scheduling.
5. Sampling defaults come from `SampleAfterValue`; load-latency aliases additionally use the latency threshold encoded through `MSRValue`.

The load-latency aliases form a threshold ladder from greater-than 4 cycles through greater-than 512 cycles. The OCR aliases form a classification matrix over request type and response/source type.

## Dependencies

This file depends on Ice Lake Xeon PMU semantics for core events, offcore response events, RTM/TX events, and MSR programming. It must be interpreted by perf code that understands:

- raw event selector fields (`EventCode`, `UMask`, `CounterMask`);
- offcore response MSR filters through `MSRIndex` and `MSRValue`;
- PEBS/load-latency sampling metadata indicated by `Data_LA`;
- counter scheduling constraints expressed by `Counter`.

Within the listed subset, `icx-metrics.json` depends on some aliases from this file, especially memory-stall, offcore, and transactional-memory-related events used in memory-bound, memory-latency, and top-down metrics.

## Integration Points

The aliases integrate with perf's event name resolver, so users can request names directly in `perf stat` or `perf record`. They also integrate with derived metrics that refer to these aliases from `MetricExpr` strings.

The OCR entries are integration points between generic perf alias handling and Intel offcore response filtering. Correct behavior requires both the event selector and the corresponding MSR filter to be programmed as a pair.

The `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` events integrate with load latency sampling and data address/latency analysis paths through `Data_LA` and threshold MSR values.

## Risks

Offcore response aliases are fragile because their meaning is encoded in opaque `MSRValue` constants. A wrong constant can still parse but count the wrong response class.

Several aliases share the same event code and differ only by MSR filters. Scheduling multiple such aliases at once may be constrained by the limited offcore filter registers and available counters.

Descriptions mention SNC behavior for some local and distant DRAM classifications. Results may be misinterpreted if users do not account for whether Sub-NUMA Cluster mode is enabled.

The latency-threshold events count randomly selected loads and note that reported latency can exceed pure memory latency. Treating these counters as exact memory-latency histograms would be misleading.

The file includes one deprecated event. Downstream metrics or user workflows should avoid relying on deprecated aliases unless compatibility requires them.

## Test and Build Signals

The most basic signal is JSON validity: `jq empty sources/linux/tools/perf/pmu-events/arch/x86/icelakex/memory.json`.

Build validation should include the perf PMU events generation path to catch schema and alias-table issues. Runtime validation on Ice Lake Xeon hardware should test representative aliases from each family: a stall event, a `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` event, an `OCR.*` event with MSR filters, an offcore outstanding event, and RTM/TX memory aliases if transactional memory support is available.

Expected failures are usually unresolved aliases, PMU scheduling errors, unsupported MSR filter programming, or counter conflicts when multiple offcore-filtered aliases are requested together.
