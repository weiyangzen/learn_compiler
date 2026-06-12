# Research: sources/linux/tools/perf/pmu-events/arch/x86/graniterapids/memory.json

## Purpose

This JSON file defines Granite Rapids memory-related PMU event aliases for Linux `perf`. It provides raw event metadata for memory stalls, cache-miss activity, load latency sampling, offcore response categories, transactional memory abort causes, and memory-order machine clears.

The file is declarative event metadata. It gives perf the event selector fields and optional MSR programming needed to expose readable names for memory pipeline behavior and offcore traffic on Granite Rapids systems.

## Important APIs/Data Structures

The top-level structure is an array of 50 event objects. Important fields are:

- `EventName`: the perf-visible event alias, such as `MEMORY_ACTIVITY.STALLS_L3_MISS`, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_128`, `OCR.READS_TO_CORE.LOCAL_DRAM`, and `TX_MEM.ABORT_CONFLICT`.
- `EventCode` and `UMask`: the event select and unit-mask values used for PMU programming.
- `Counter`: the allowed counter set for the event.
- `CounterMask`: optional threshold qualifier used by cycle/stall events and outstanding-request events.
- `MSRIndex` and `MSRValue`: offcore or precise-latency filter programming for events that require model-specific register configuration.
- `Data_LA`: marks load-latency data address sampling support for the `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` family.
- `SampleAfterValue`: default sampling period.
- `BriefDescription` and `PublicDescription`: user-facing documentation.

Event families include `CYCLE_ACTIVITY`, `MEMORY_ACTIVITY`, `MEM_TRANS_RETIRED`, `OCR`, `OFFCORE_REQUESTS`, `OFFCORE_REQUESTS_OUTSTANDING`, `RTM_RETIRED`, `TX_MEM`, and `MACHINE_CLEARS`.

## Control Flow

There is no executable control flow. Perf's event tooling consumes the JSON as follows:

1. Parse each event object in the Granite Rapids memory event array.
2. Generate or register perf event aliases with their raw event select, mask, counter, and optional MSR fields.
3. Resolve user requests such as `perf stat -e OCR.DEMAND_DATA_RD.LOCAL_DRAM`.
4. Program the PMU counters and any required offcore or load-latency MSR filters.
5. Collect counts or samples and display them under the symbolic alias.

For load-latency events, the latency threshold is encoded through the event name and MSR value. For offcore response events, `MSRValue` selects the memory response class, such as local DRAM, remote DRAM, L3 miss, reads-to-core, or write estimates.

## Dependencies

This file depends on the common perf PMU event JSON schema and on Granite Rapids hardware event definitions. It also depends on model-specific MSR behavior for offcore response and memory transaction retired latency events.

Higher-level metrics in `gnr-metrics.json` can reference these aliases for memory bandwidth, latency, NUMA locality, TLB and cache miss behavior, offcore traffic, and transactional abort analysis.

The events assume availability of Granite Rapids PMU features for cache-miss stall accounting, demand data/code/RFO offcore response filters, load-latency sampling, RTM retired events, and memory transaction abort classifications.

## Integration Points

The file integrates with perf's generated Granite Rapids PMU event tables and with metric expressions that build memory analysis from raw counts. Common integration areas include:

- Cache and pipeline stall metrics using `CYCLE_ACTIVITY.*` and `MEMORY_ACTIVITY.*`.
- Load latency metrics using `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*`.
- Offcore and NUMA metrics using `OCR.*` and `OFFCORE_REQUESTS*`.
- Transactional memory diagnostics using `RTM_RETIRED.*` and `TX_MEM.*`.
- Correctness and ordering analysis using `MACHINE_CLEARS.MEMORY_ORDERING`.

These aliases are expected to be available through `perf list` and selectable through `perf stat` or `perf record` on matching hardware.

## Risks

MSR filter correctness is the largest risk. Many offcore and load-latency events share similar event selectors and differ mainly in `MSRValue`; a wrong bit mask can redirect an alias to a different memory response category while leaving the JSON valid.

Latency threshold aliases are easy to confuse. The `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` entries differ by threshold and MSR value, so copy/paste mistakes could produce incorrect sampled latency distributions.

Counter constraints and sampling periods also matter. Events using special counters, load-latency address sampling, or offcore filters may not compose with every other event in a perf session. Some events are inherently platform-specific and may fail or return zero on systems without the corresponding feature enabled.

## Test/Build Signals

`jq` parses the file as an array with 50 entries. Build-time validation should catch malformed JSON, duplicate aliases, and schema issues in the perf PMU event generation path.

Runtime signals include `perf list` exposing the memory aliases, `perf stat` accepting representative events such as `MEMORY_ACTIVITY.STALLS_L2_MISS` and `OCR.READS_TO_CORE.LOCAL_DRAM`, and `perf record` supporting latency sampling events where the hardware permits it. Metric smoke tests should verify that Granite Rapids memory metrics using these aliases resolve without missing-event or invalid-MSR errors.
