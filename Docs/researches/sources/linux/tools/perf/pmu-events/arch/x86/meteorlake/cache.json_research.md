# Research: sources/linux/tools/perf/pmu-events/arch/x86/meteorlake/cache.json

## Purpose

This file defines Meteor Lake cache and memory-access PMU events for perf. It spans L1D behavior, L2 line fills and evictions, L2 request hit/miss classes, LLC references and misses, memory-bound stalls, retired memory instructions, memory load retirement by cache level, offcore response filters, outstanding offcore requests, software prefetches, bus locks, and instruction-cache frontend bound signaling.

The purpose is to provide symbolic perf events for cache hierarchy and memory-access diagnosis on Meteor Lake hybrid PMUs.

## Important APIs/data structures

The file is a JSON array of 162 event objects. Standard fields include `EventName`, `EventCode`, `UMask`, `Counter`, `Unit`, `BriefDescription`, `PublicDescription`, and `SampleAfterValue`. Some events include special fields such as `CounterMask`, `EdgeDetect`, `Data_LA`, `MSRIndex`, and `MSRValue`.

Important families include `L1D.*`, `L1D_PEND_MISS.*`, `L2_LINES_IN.*`, `L2_LINES_OUT.*`, `L2_REQUEST.*`, `L2_RQSTS.*`, `LONGEST_LAT_CACHE.*`, `MEM_BOUND_STALLS_IFETCH.*`, `MEM_BOUND_STALLS_LOAD.*`, `MEM_INST_RETIRED.*`, `MEM_LOAD_RETIRED.*`, `MEM_LOAD_L3_HIT_RETIRED.*`, `OCR.*`, `OFFCORE_REQUESTS.*`, `OFFCORE_REQUESTS_OUTSTANDING.*`, `SW_PREFETCH_ACCESS.*`, and `TOPDOWN_FE_BOUND.ICACHE`.

The file contains both `cpu_core` and `cpu_atom` entries. Some names appear twice with different unit-specific encodings or descriptions, such as `L2_LINES_OUT.NON_SILENT`, `LONGEST_LAT_CACHE.MISS`, `LONGEST_LAT_CACHE.REFERENCE`, and several `OCR.*` names.

## Control flow

There is no executable control flow. Perf reads the JSON event array, builds architecture-specific event metadata, and resolves user-selected event names to PMU-specific programming fields. For offcore response events, `MSRIndex` and `MSRValue` extend normal event programming with filter MSR configuration.

The data flow separates cache-level behavior from retired-instruction behavior. L1 and L2 request events describe cache hierarchy activity, `MEM_INST_RETIRED.*` and `MEM_LOAD_RETIRED.*` describe retired instruction outcomes, and offcore events describe request/response classes beyond local cache lookup.

## Dependencies

The file depends on Meteor Lake PMU encodings, perf's JSON schema, hybrid PMU support for `cpu_core` and `cpu_atom`, PEBS or data-address sampling semantics where `Data_LA: 1` appears, and offcore response MSR support for `OCR.*` events.

The file also depends on perf preserving alias-style descriptions. Several events explicitly state that they are aliases of other event names, such as `L2_REQUEST.ALL` and `L2_RQSTS.REFERENCES`.

## Integration points

The events integrate with `perf list`, `perf stat`, sampling setup, cache-miss analysis, memory-bound top-down metrics, and offcore response analysis. `L1D_PEND_MISS.*` can support fill-buffer pressure diagnosis; `L2_RQSTS.*` supports L2 hit/miss breakdowns; `LONGEST_LAT_CACHE.*` supports LLC miss ratios; `MEM_BOUND_STALLS_*` connects cache misses to stall cycles; and `OCR.*` plus `OFFCORE_REQUESTS*` connect core requests to uncore or memory responses.

The retired memory instruction events with `Data_LA` are integration points for analyses that need data linear-address attribution.

## Risks

The main risk is semantic overlap. Alias pairs and repeated names can lead to double counting or wrong event selection if tooling treats names as globally unique without `Unit`. Offcore response entries are especially sensitive because `MSRValue` controls the counted response type.

Another risk is mixing request counts, retired-instruction counts, and stall-cycle counts in derived formulas without normalization. Some atom events describe LLC behavior conditionally depending on whether the core has access to an L3 cache; that must be considered when comparing across system configurations.

## Test/build signals

Useful validation includes `jq` parsing, perf PMU table generation, and `perf list` showing Meteor Lake cache events under both core and atom PMUs. Hardware validation should exercise memory streaming, pointer chasing, software prefetches, and cache-resident workloads to check that L1/L2/LLC and offcore counters move plausibly.

For this work item, `jq` parsed the file and reported 162 event objects.
