# Research: sources/linux/tools/perf/pmu-events/arch/x86/elkhartlake/cache.json

## Purpose

This JSON file defines Elkhart Lake core PMU cache, load-retirement, and memory-stall events for Linux `perf`. It gives perf's PMU event generator the event names, event codes, masks, counter constraints, sampling defaults, and descriptions needed to expose architecturally model-specific cache telemetry such as L2 requests, LLC references, load-hit levels, store-buffer stalls, prefetch behavior, and offcore-response-derived cache outcomes.

The file contains 120 event records. It is declarative data, not executable code, but it directly affects which symbolic event names users can request with `perf stat` or `perf record` on matching Elkhart Lake systems.

## Important APIs/Data Structures

The top-level structure is a JSON array of event objects. Important fields include `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, and `PublicDescription`. Some events add `PEBS` and `Data_LA` for precise load attribution, while selected offcore-response events use `MSRIndex` and `MSRValue` to program extra model-specific filters. A small number of records are marked with `Deprecated`.

Major event families include `L2_REQUEST.*`, `LONGEST_LAT_CACHE.*`, `MEM_BOUND_STALLS.*`, `MEM_LOAD_UOPS_RETIRED.*`, `MEM_LOAD_UOPS_L3_HIT_RETIRED.*`, `MEM_UOPS_RETIRED.*`, `OFFCORE_RESPONSE.*`, `OFFCORE_REQUESTS.*`, and `SW_PREFETCH_ACCESS.*`. Most programmable events are constrained to counters `0,1,2,3`, with fixed-counter events not present in this cache category.

## Control Flow

Perf's build-time PMU event tooling parses this array, validates the JSON schema, and converts each event object into generated event tables. At runtime, a user-visible event name such as `L2_REQUEST.MISS` resolves to its encoded `EventCode` and `UMask`, plus any auxiliary MSR programming if the event needs offcore filtering.

There is no intra-file procedural control flow. The effective flow is data lookup: CPU model selection chooses the Elkhart Lake map, category files are merged into the generated PMU table, and perf configures the core PMU from the selected record.

## Dependencies

This file depends on Linux perf's pmu-events JSON schema and the x86 PMU backend's support for fields like `EventCode`, `UMask`, `Counter`, `PEBS`, `Data_LA`, `MSRIndex`, and `MSRValue`. It also depends on Elkhart Lake hardware semantics for L2 queues, LLC behavior, PEBS load latency attribution, and offcore response filtering.

The file is related to `counter.json`, which declares that Elkhart Lake has four generic core counters and three fixed counters. Metric files, including `ehl-metrics.json`, reference events from this file, for example `LONGEST_LAT_CACHE.MISS` in the L3 cache fill bandwidth metric.

## Integration Points

Generated perf event tables integrate these definitions with `perf list`, `perf stat -e`, and sampling workflows. The `MEM_LOAD_UOPS_RETIRED.*` entries integrate with PEBS and data linear-address sampling through `PEBS` and `Data_LA`. The `OFFCORE_RESPONSE.*` entries integrate with offcore MSR programming, so the event name is not fully described by only event code and umask.

The event naming convention also integrates with metrics and user scripts that assume Intel-style event namespaces. Changes to names such as `LONGEST_LAT_CACHE.MISS` or `MEM_BOUND_STALLS.LOAD` would break formulas or command lines that refer to them symbolically.

## Risks

The highest risk is semantic drift between the JSON and Intel's Elkhart Lake PMU specification, especially for events that share the same `EventCode` and `UMask` but differ by `MSRValue`. Incorrect offcore MSR values can silently count the wrong response class.

Deprecated events require care because retaining them helps compatibility, but metrics and documentation should prefer replacement events. PEBS-tagged events risk misbehavior if a counter or sampling mode does not actually support precise attribution on the target CPU stepping. Another risk is overcount interpretation: many events are per-core, and several cache descriptions include prefetches, rejects, or recycles differently.

## Test/Build Signals

Useful validation signals include successful JSON parsing with `jq`, successful perf pmu-events generation during the Linux tools build, and appearance of these symbols under `perf list` on an Elkhart Lake-capable build. Runtime smoke tests should include `perf stat -e L2_REQUEST.MISS,LONGEST_LAT_CACHE.REFERENCE` and a PEBS-capable sampling check for a `MEM_LOAD_UOPS_RETIRED.*` event on matching hardware.

For source-only verification, the file currently parses as a 120-record JSON array and uses the expected perf event fields for Elkhart Lake cache metadata.
