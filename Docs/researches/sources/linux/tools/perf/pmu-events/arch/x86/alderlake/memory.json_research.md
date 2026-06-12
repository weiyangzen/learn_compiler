# Research: sources/linux/tools/perf/pmu-events/arch/x86/alderlake/memory.json

## Purpose

`memory.json` defines Alder Lake core PMU events for memory stalls, load-head blocking, memory activity, load-latency sampling thresholds, memory-ordering machine clears, offcore DRAM/L3-miss responses, and outstanding offcore request occupancy. It complements `cache.json` by emphasizing latency, stall, and offcore miss behavior rather than cache structure events alone.

The file contains 38 records and 34 unique event names, with several expected duplicate names for unit-specific or response-filter-specific variants.

## Important APIs and Data Structures

The file is a JSON array of event dictionaries. Standard fields are `EventName`, `BriefDescription`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, and `Unit`.

Important optional fields include:

- `CounterMask`: used for cycle-threshold stall and outstanding-request events.
- `MSRIndex` and `MSRValue`: used for load-latency thresholds and offcore response filters.
- `Data_LA`: marks load/store sampling events that can provide a data linear address.
- `PublicDescription`: longer user-facing details for selected records.

Main event families are `CYCLE_ACTIVITY`, `LD_HEAD`, `MACHINE_CLEARS`, `MEMORY_ACTIVITY`, `MEM_TRANS_RETIRED`, `OCR`, `OFFCORE_REQUESTS`, and `OFFCORE_REQUESTS_OUTSTANDING`.

## Control Flow

The file has no executable control flow. Perf uses it as follows:

1. The pmu-events generator parses the event array with other Alder Lake tables.
2. Event aliases are generated for `cpu_core` and `cpu_atom`.
3. Direct selections or metric references resolve to a raw event encoding.
4. For load-latency and offcore-response records, perf programs the event and the required MSR selector.
5. Counts are reported directly or used by memory-bound and top-down derived metrics.

The `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_*` records form a threshold series from low latency through high-latency loads, while `OCR.*` records classify offcore demand and prefetch responses.

## Dependencies

The file depends on perf support for hybrid PMU units and x86 model-specific selectors. Load-latency threshold events use MSR `0x3F6`; offcore response records use `0x1a6` and `0x1a7`.

Memory metrics in `adl-metrics.json` and related perf top-down logic can reference these aliases for `MemoryBound`, `MemoryLat`, `MemoryBW`, `MemOffcore`, `Load_Store_Miss`, and DRAM-bound categories.

## Integration Points

The records integrate with direct `perf stat` event counting, load-latency sampling, offcore-response analysis, and top-down memory bottleneck metrics. `Data_LA` integrates with sampling workflows that attribute memory latency to data addresses.

`OCR.DEMAND_*` records are integration points with the offcore response machinery. `OFFCORE_REQUESTS_OUTSTANDING.*` records integrate with occupancy-style metrics that use counter masks to count cycles with a qualified number of outstanding misses.

## Risks

MSR-backed event encodings are the main correctness risk. Several duplicate event names, including `OCR.DEMAND_DATA_RD.DRAM`, `OCR.DEMAND_DATA_RD.L3_MISS`, and `OCR.DEMAND_RFO.L3_MISS`, use different response masks; consumers must not collapse them blindly.

Load-latency thresholds depend on precise `MSRValue` settings. An incorrect threshold mask can move events between latency buckets while still collecting data.

Counter-mask stall events count qualified cycles, not transactions. Metrics must preserve whether an event measures stalls, cycles, or occurrences.

## Test and Build Signals

Useful checks include:

- `jq empty sources/linux/tools/perf/pmu-events/arch/x86/alderlake/memory.json` succeeds.
- The file contains 38 records and 34 unique event names.
- Units are limited to `cpu_core` and `cpu_atom`.
- Load-latency events carry `MSRIndex` `0x3F6`; offcore events carry `0x1a6,0x1a7`.
- Representative aliases include `CYCLE_ACTIVITY.STALLS_L3_MISS`, `LD_HEAD.ANY_AT_RET`, `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_128`, and `OFFCORE_REQUESTS_OUTSTANDING.DEMAND_DATA_RD`.
- Perf PMU table generation should preserve `CounterMask`, `Data_LA`, and MSR fields without parse or schema errors.
