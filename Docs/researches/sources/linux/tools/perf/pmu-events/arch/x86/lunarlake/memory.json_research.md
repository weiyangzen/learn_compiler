# Research: sources/linux/tools/perf/pmu-events/arch/x86/lunarlake/memory.json

## Purpose

This file defines Lunar Lake memory-related PMU events for Linux `perf`. It is a JSON array of hardware event descriptors covering atom load-head stalls, memory ordering machine clears, core load-latency sampling, misaligned page splits, offcore response events, L3-miss request counts, and outstanding offcore-request cycles.

The file contains 42 event objects: 24 entries for `cpu_atom` and 18 entries for `cpu_core`. It complements `lnl-metrics.json` by providing raw events used in memory execution, memory latency, memory bandwidth, false sharing, and machine-clear formulas.

## Important APIs/Data Structures

Each object is a perf event descriptor with fields such as:

- `EventName`: symbolic name such as `LD_HEAD.ANY_AT_RET`, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_128`, `OCR.DEMAND_DATA_RD.L3_MISS`, or `OFFCORE_REQUESTS_OUTSTANDING.L3_MISS_DEMAND_DATA_RD`.
- `EventCode` and `UMask`: PMU selector values.
- `Unit`: `cpu_atom` or `cpu_core`.
- `Counter`: counter availability.
- `BriefDescription` and sometimes `PublicDescription`: event semantics.
- `SampleAfterValue`: sampling period hint.

Optional fields provide important event-specific behavior:

- `Data_LA` marks load-address/data-linear-address sampling events in the `MEM_TRANS_RETIRED.*` family and `MEM_TRANS_RETIRED.STORE_SAMPLE`.
- `MSRIndex` and `MSRValue` configure threshold or offcore response filters. Load-latency events use MSR `0x3F6` with thresholds from `0x4` through `0x800`; `OCR.*` events use offcore response filter values.
- `CounterMask` appears on `OFFCORE_REQUESTS_OUTSTANDING.CYCLES_WITH_L3_MISS_DEMAND_DATA_RD` to count cycles with outstanding matching requests.

Major event families are:

- `LD_HEAD.*`: atom load-buffer head stall cycles, including total stalls, retire-blocking stalls, L1 misses, pagewalks, store address matches, store data forwarding blocks, write-combining/request-buffer full cases, and other pipeline blocks.
- `MACHINE_CLEARS.*`: memory ordering clears for atom and core, plus atom fast memory-ordering clears.
- `MEM_TRANS_RETIRED.*`: core sampled load latency thresholds and store sampling.
- `MISALIGN_MEM_REF.*`: atom load and store page split events.
- `OCR.*`: offcore response filters for code reads, data reads, RFOs, DRAM, and L3 misses, mostly atom with selected core variants.
- `OFFCORE_REQUESTS.*` and `OFFCORE_REQUESTS_OUTSTANDING.*`: core demand-data L3 miss requests and outstanding request/cycle accounting.

## Control Flow

There is no executable control flow. The data is consumed as follows:

1. Perf's pmu-events build tooling reads the JSON array.
2. Event descriptors are registered under `cpu_atom` or `cpu_core`.
3. When users request memory events or metrics, perf resolves symbolic event names to these descriptors.
4. For MSR-filtered events, perf must program both the event selector and the associated MSR filter value.
5. For load-latency events, `Data_LA` and MSR threshold values guide sampling and latency qualification.
6. Metrics in `lnl-metrics.json` consume selected events to compute normalized ratios, bandwidths, latencies, or bottleneck percentages.

The consumer-side branch points are unit selection and optional-field handling.

## Dependencies

This file depends on the perf PMU event JSON schema and Lunar Lake hardware PMU encodings. It also depends on perf support for data-address sampling, MSR-configured load-latency thresholds, and offcore response filters.

Within the listed subset, `lnl-metrics.json` references several of this file's events:

- Atom memory-execution formulas use `LD_HEAD.ANY_AT_RET`, `LD_HEAD.L1_BOUND_AT_RET`, `LD_HEAD.L1_MISS_AT_RET`, `LD_HEAD.PGWALK_AT_RET`, `LD_HEAD.ST_ADDR_AT_RET`, and `LD_HEAD.OTHER_AT_RET`.
- Atom DTLB and load-bound informational metrics use `LD_HEAD.PGWALK_AT_RET` and related load-head stall events.
- Atom machine-clear metrics use `MACHINE_CLEARS.MEMORY_ORDERING`.
- Core memory-latency formulas reference `OFFCORE_REQUESTS.L3_MISS_DEMAND_DATA_RD` and `OFFCORE_REQUESTS_OUTSTANDING.L3_MISS_DEMAND_DATA_RD`.
- Core bandwidth and sharing formulas reference `OCR.*` and offcore-request families.

Many memory metrics in `lnl-metrics.json` also depend on event names not defined in this specific file, such as store-retired, DTLB, L1/L2 cache, lock-load, and general cycle/instruction events.

## Integration Points

This file integrates with perf's raw event lookup for memory profiling. Direct event users can collect stall cycles, machine clears, page splits, sampled latency thresholds, and offcore request counts by name.

It also integrates with topdown and bottleneck metrics. Atom `LD_HEAD.*` events feed memory-execution-bound breakdowns, while core `OFFCORE_REQUESTS*` and `OCR.*` events feed memory latency, bandwidth, DRAM/L3 miss, RFO, false sharing, and synchronization-related metrics in `lnl-metrics.json`.

Sampling integration is especially important for `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*`, because these events are designed for randomly selected retired loads above configured latency thresholds. The `Data_LA` field indicates that address information can be captured for sampled memory transactions.

## Risks

Unit-specific duplicates require care. `MACHINE_CLEARS.MEMORY_ORDERING`, `OCR.DEMAND_DATA_RD.DRAM`, `OCR.DEMAND_DATA_RD.L3_MISS`, and `OCR.DEMAND_RFO.L3_MISS` appear with both atom and core units but different encodings or filter styles.

MSR fields are required for correct semantics on load-latency and OCR events. Omitting `MSRIndex` or `MSRValue` would turn thresholded or filtered events into ambiguous raw counts.

`MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` descriptions state that reported latency may exceed pure memory latency because the measured interval is first dispatch to completion. Consumers should not interpret these as direct DRAM latency measurements.

Some atom `LD_HEAD.*_AT_RET` events combine a load-head condition with retirement stall state. Mixing them with non-`AT_RET` variants can double count or change the denominator in derived metrics.

The `PublicDescription` for core `MACHINE_CLEARS.MEMORY_ORDERING` contains a typo (`dye` instead of `due`), which is harmless for perf operation but can surface in generated documentation.

## Test/Build Signals

The file parses as valid JSON and contains 42 event objects. A schema scan found the keys `BriefDescription`, `Counter`, `CounterMask`, `Data_LA`, `EventCode`, `EventName`, `MSRIndex`, `MSRValue`, `PublicDescription`, `SampleAfterValue`, `UMask`, and `Unit`.

Distribution by unit is 24 `cpu_atom` entries and 18 `cpu_core` entries. Event-family counts are: 14 `LD_HEAD`, 3 `MACHINE_CLEARS`, 11 `MEM_TRANS_RETIRED`, 2 `MISALIGN_MEM_REF`, 9 `OCR`, 1 `OFFCORE_REQUESTS`, and 2 `OFFCORE_REQUESTS_OUTSTANDING`.

Useful validation commands for this file are:

```sh
jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/lunarlake/memory.json
jq -r '.[].Unit' sources/linux/tools/perf/pmu-events/arch/x86/lunarlake/memory.json | sort | uniq -c
jq -r '.[].EventName' sources/linux/tools/perf/pmu-events/arch/x86/lunarlake/memory.json | sed 's/\\..*//' | sort | uniq -c
```
