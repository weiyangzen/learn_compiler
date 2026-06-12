# Research: sources/linux/tools/perf/pmu-events/arch/x86/nehalemex/cache.json

## Purpose

`cache.json` defines 319 Nehalem EX cache and cache-adjacent events for perf. It covers L1D cache states, L1 writebacks, L1I events, L2 requests and transactions, cache locks, prefetches, store blocks, load retirement by cache level, memory latency thresholds, and many offcore response filters.

The file is the main Nehalem EX source for cache hierarchy analysis and offcore response attribution.

## Important APIs and Data Structures

The file is a JSON array of event dictionaries. Common fields are `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Counter`, and `SampleAfterValue`; some entries also carry `PEBS`, `MSRIndex`, or `MSRValue`.

Important families include `L1D`, `L1D_CACHE_LD`, `L1D_CACHE_ST`, `L1D_WB_L2`, `L1I`, `L2_RQSTS`, `L2_DATA_RQSTS`, `L2_WRITE`, `L2_TRANSACTIONS`, `L2_LINES_IN`, `L2_LINES_OUT`, `LONGEST_LAT_CACHE`, `MEM_LOAD_RETIRED`, `MEM_INST_RETIRED`, `OFFCORE_REQUESTS`, `OFFCORE_RESPONSE`, `SQ_MISC`, and `STORE_BLOCKS`.

The `MEM_INST_RETIRED.LATENCY_ABOVE_THRESHOLD_*` events are PEBS events tied to `MSRIndex` `0x3F6` and counter `3`. Many `OFFCORE_RESPONSE.*` entries carry MSR filter values and are constrained to specific counters such as `2`.

## Control Flow

The JSON has no executable control flow. Perf generation turns entries into event aliases. At runtime, ordinary cache entries program event selector and unit-mask fields, while MSR-backed entries additionally program the listed MSR filter value before counting.

PEBS entries provide precise sampling support for retired load/cache-latency events. Counter-specific entries must be scheduled on their listed counters.

## Dependencies

The file depends on Nehalem EX cache event encodings, MSR filter semantics for offcore response and memory latency threshold events, and perf's ability to preserve counter constraints.

It depends on the same architecture directory's `counter.json` for the core PMU capacity model. It also complements `memory.json`, which contains a smaller memory-focused offcore subset, and `virtual-memory.json`, which separates translation misses from cache misses.

## Integration Points

The aliases integrate with `perf list`, `perf stat`, and PEBS sampling. L1 and L2 families support cache-local investigations, `MEM_LOAD_RETIRED.*` and `MEM_INST_RETIRED.*` support retired-load and latency analysis, and `OFFCORE_RESPONSE.*` supports locality analysis across local cache, local DRAM, remote cache, and remote DRAM outcomes.

The file also provides denominator and filter events for higher-level cache metrics, especially LLC miss behavior and latency-above-threshold studies.

## Risks

The largest risk is MSR filter drift. `OFFCORE_RESPONSE.*` entries often share `EventCode` `0xB7` and `UMask` `0x1`; their meaning comes from `MSRIndex` and `MSRValue`, so losing those fields would collapse distinct events into the same raw selector.

Counter constraints are significant: threshold latency events use counter `3`, and many offcore events use counter `2`. A generator or scheduler that ignores `Counter` can produce invalid event groups.

The file has many close variants for MESI states, request types, prefetches, and locality outcomes. Description or mask mistakes can produce plausible but wrong performance conclusions.

## Test and Build Signals

Useful checks include:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/nehalemex/cache.json` reports 319 entries.
- Expected families include `L1D_CACHE_LD`, `L2_RQSTS`, `MEM_LOAD_RETIRED`, `MEM_INST_RETIRED`, and `OFFCORE_RESPONSE`.
- MSR-backed events retain `MSRIndex` and `MSRValue` fields where present.
- PEBS entries are present for retired memory latency and retired load cache-level events.
- Perf generation should preserve counter constraints, especially counter `2` for offcore filters and counter `3` for latency-threshold events.
