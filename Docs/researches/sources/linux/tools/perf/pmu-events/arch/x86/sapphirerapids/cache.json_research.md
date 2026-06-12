# Research: sources/linux/tools/perf/pmu-events/arch/x86/sapphirerapids/cache.json

## Purpose
This JSON file defines Sapphire Rapids core PMU events for cache, cache-coherency, load/store retirement, offcore request, snoop, and prefetch analysis. It is a perf pmu-events data source rather than executable code: perf's event table generator consumes the array and exposes the named events to `perf list`, metric formulas, and `perf stat`/`perf record` event selection on matching x86 CPU models.

## Important APIs/data structures
The file is a JSON array of 132 event objects. The main schema fields are `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, `PublicDescription`, and `SampleAfterValue`. Some events add precision or programming modifiers such as `CounterMask`, `EdgeDetect`, `Data_LA`, `MSRIndex`, `MSRValue`, or `Deprecated`.

Important event families include `L1D.*`, `L1D_PEND_MISS.*`, `L2_LINES_*`, `L2_REQUEST.*`, `L2_RQSTS.*`, `LONGEST_LAT_CACHE.*`, `MEM_INST_RETIRED.*`, `MEM_LOAD_RETIRED.*`, `MEM_LOAD_L3_*_RETIRED.*`, `OCR.*`, `OFFCORE_REQUESTS.*`, `OFFCORE_REQUESTS_OUTSTANDING.*`, `CORE_SNOOP_RESPONSE.*`, `SQ_MISC.BUS_LOCK`, and `SW_PREFETCH_ACCESS.*`.

## Control flow
There is no runtime control flow in the file. The practical flow is declarative: the pmu-events tooling parses each object, maps `EventName` to event selector fields, emits generated C tables, and perf later programs the selected event through the core PMU or through model-specific offcore response MSRs when `MSRIndex`/`MSRValue` are present.

## Dependencies
This file depends on the perf pmu-events JSON schema and on Sapphire Rapids hardware semantics for event select, unit mask, counter constraints, and offcore response filters. The `Counter` fields constrain usable programmable counters, while `MSRIndex`/`MSRValue` entries depend on perf knowing how to program offcore response filter registers.

## Integration points
The events integrate with the Sapphire Rapids architecture directory under `tools/perf/pmu-events/arch/x86/sapphirerapids`. They are available to raw event lookup, higher-level metric expressions in sibling metric JSON files, and any generated perf map for Sapphire Rapids. The offcore and OCR events are especially likely to be referenced by memory-bound, cache-miss, prefetch, snoop, and data-sharing metrics.

## Risks
The largest risk is semantic drift between Intel event documentation and these event encodings, especially for offcore `MSRValue` filters and snoop-state distinctions. Counter constraints can also cause multiplexing or scheduling failures if metrics combine too many events limited to counters `0,1,2,3`. Deprecated entries should remain for compatibility but can mislead new metric formulas if selected accidentally.

## Test/build signals
Useful build signals are successful JSON parsing and successful perf pmu-events table generation. Functional signals include `perf list` showing representative names such as `L2_RQSTS.ALL_DEMAND_MISS`, `MEM_LOAD_RETIRED.L3_MISS`, and `OFFCORE_REQUESTS_OUTSTANDING.DEMAND_DATA_RD`, plus `perf stat -e` accepting those names on Sapphire Rapids. Formula-level validation should check sibling metrics that consume OCR/offcore events for unresolved event names.
