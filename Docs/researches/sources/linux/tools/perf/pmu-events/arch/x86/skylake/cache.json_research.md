# Research: sources/linux/tools/perf/pmu-events/arch/x86/skylake/cache.json

## Purpose

This file describes Skylake cache, load, prefetch, and offcore-response hardware performance events for Linux perf's PMU event table. It is a JSON array of 243 event records that maps user-facing event names such as `L1D.REPLACEMENT`, `L2_RQSTS.*`, `MEM_LOAD_RETIRED.*`, and `OFFCORE_RESPONSE.*` to raw event selectors and qualifiers.

## Important APIs/data structures

The primary data structure is a list of event objects. Common fields are `EventName`, `EventCode`, `UMask`, `BriefDescription`, `PublicDescription`, `Counter`, and `SampleAfterValue`. Several records add hardware qualifiers: `CounterMask` for thresholded cycle/count events, `AnyThread` for physical-core scoped counting, `PEBS` and `Data_LA` for precise load-related sampling, `MSRIndex`/`MSRValue` for offcore response and precise-memory filters, `Errata` for known hardware caveats, and `Deprecated` for an old alias.

Major event families include L1D pending miss events, L2 line/request events, last-level cache references, retired memory instructions, retired load hit/miss location events, offcore request/outstanding events, a large `OFFCORE_RESPONSE.*` matrix, split-lock detection, and software prefetch access events.

## Control flow

There is no runtime control flow in the file. Perf tooling loads the JSON as declarative metadata, validates the objects, and converts a selected `EventName` into the encoded `EventCode`, `UMask`, optional counter mask, and optional model-specific register filter. The `OFFCORE_RESPONSE.*` entries rely on `MSRIndex`/`MSRValue` pairs to describe request type, supplier/cache level, and snoop status.

## Dependencies

The file depends on the perf PMU events JSON schema understood by `tools/perf/pmu-events`. It also depends on Skylake PMU semantics: generic counters `0,1,2,3`, PEBS support for precise memory events, and offcore-response MSRs. Descriptions and event encodings must stay consistent with Intel Skylake event definitions and the surrounding Skylake PMU event map.

## Integration points

Perf integrates this file when generating or reading architecture-specific event tables for `arch/x86/skylake`. Users reach these definitions through event aliases in commands such as `perf stat -e L2_RQSTS.REFERENCES` or through metrics that reference these event names. The file also complements `memory.json`, which contains L3-miss and transactional-memory-oriented memory events, and `metricgroups.json`, which names groups that higher-level metrics may use.

## Risks

The largest risk is the dense `OFFCORE_RESPONSE.*` matrix: small mistakes in `MSRValue` can silently count a different request or snoop class. PEBS and `Data_LA` records are precise-sampling sensitive and need correct `PEBS` level and MSR setup. `LONGEST_LAT_CACHE.MISS` and `LONGEST_LAT_CACHE.REFERENCE` carry `SKL057` errata, and consumers should preserve that metadata. `L2_LINES_OUT.USELESS_PREF` is marked deprecated and should not be treated as the preferred spelling over `L2_LINES_OUT.USELESS_HWPF`.

## Test/build signals

Useful validation signals are successful JSON parsing, perf PMU event table generation, and absence of duplicate or malformed event aliases. A focused check can run `jq` over the file and verify that all event records have `EventName`, `EventCode`, and `UMask` except where perf explicitly permits otherwise. Runtime smoke coverage would use `perf list` on Skylake-capable systems and sample representative aliases from L1D, L2, PEBS memory, and offcore response families.
