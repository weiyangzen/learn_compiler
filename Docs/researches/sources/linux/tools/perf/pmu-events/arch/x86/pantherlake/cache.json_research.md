# Research: sources/linux/tools/perf/pmu-events/arch/x86/pantherlake/cache.json

## Purpose

This file is a Panther Lake perf PMU event table for cache, memory-retirement, offcore request, and cache-related topdown events. It contains 151 JSON event objects for `cpu_core` and `cpu_atom`, giving perf enough metadata to expose named events such as `L1D.REPLACEMENT`, `L2_RQSTS.MISS`, `MEM_LOAD_RETIRED.L3_MISS`, `OCR.DEMAND_DATA_RD.ANY_RESPONSE`, and `OFFCORE_REQUESTS_OUTSTANDING.DEMAND_DATA_RD`.

## Important APIs and Data Structures

The only data structure is a JSON array of event descriptor objects. Common keys are `EventName`, `EventCode`, `UMask`, `Unit`, `Counter`, `SampleAfterValue`, `BriefDescription`, and usually `PublicDescription`. Some entries add `CounterMask` for cycle-qualified counts, `Data_LA` for load-address capable events, and `MSRIndex`/`MSRValue` for PEBS latency and offcore-response filter programming.

Major event families include L1D replacement and miss pressure, L2 line/request events, longest-latency cache references and misses, retired memory instruction and uop events, L3 hit/miss load-source events, memory scheduler blocking, offcore requests, offcore outstanding occupancy, software prefetch access, and `TOPDOWN_FE_BOUND.ICACHE`.

## Control Flow

There is no executable control flow. The effective flow is data-driven: perf's PMU event tooling parses the array, validates the fields, generates internal event tables, and later maps user-facing event names to raw event selectors plus unit, counter, PEBS, and MSR constraints. Duplicate event names can appear with different `Unit` values or masks, so consumers must select the descriptor matching the active PMU.

## Dependencies

The descriptors depend on the perf pmu-events JSON schema understood by Linux tools/perf. They also depend on Panther Lake architectural PMU encodings: `EventCode`, `UMask`, `Counter`, `CounterMask`, `MSRIndex`, `MSRValue`, and `Data_LA` all assume hardware support for the named `cpu_core` or `cpu_atom` PMU. The file also depends on `counter.json` for the number of generic and fixed counters available per PMU unit.

## Integration Points

Integration is through the x86 Panther Lake event-map directory. Generated perf tables can expose these names to `perf list`, accept them in `perf stat` and `perf record`, and use `SampleAfterValue` as a default sampling period. PEBS-oriented memory events integrate with load-address sampling through `Data_LA`, while offcore and OCR events integrate with model-specific registers through `MSRIndex` and `MSRValue`.

## Risks

Several names are aliases or duplicates, including `L2_REQUEST.ALL`, `L2_REQUEST.MISS`, `LONGEST_LAT_CACHE.MISS`, `LONGEST_LAT_CACHE.REFERENCE`, and OCR demand events split across core and atom units. A consumer that keys only on `EventName` may collapse distinct descriptors. Events with `MSRIndex`/`MSRValue` are sensitive to exact offcore filter programming, and latency events with low `SampleAfterValue` values have different sampling behavior from ordinary counting events. `Counter` restrictions and `CounterMask` requirements must be preserved or events may schedule incorrectly.

## Test and Build Signals

This file should parse as valid JSON and preserve required perf event fields. Useful signals are successful `jq` parsing, successful pmu-events generation in the perf build, and `perf list` showing Panther Lake cache and memory events under the correct `cpu_core` or `cpu_atom` PMU. Runtime smoke tests should check representative raw events, a PEBS load-address event, and an offcore/OCR event because those exercise the special fields.
