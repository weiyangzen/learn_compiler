# Research: sources/linux/tools/perf/pmu-events/arch/x86/meteorlake/frontend.json

## Purpose
Defines Meteor Lake frontend PMU aliases for perf. The 58 JSON entries cover branch resteers, decode stalls, DSB/MITE/MS frontend delivery, instruction-cache stalls, frontend-retired attribution, and IDQ uop delivery signals across the hybrid `cpu_core` and `cpu_atom` PMUs.

## Important APIs/data structures
The top-level data structure is a JSON array of raw event objects. Each object is an alias record keyed by `EventName`, with PMU programming fields such as `EventCode`, `UMask`, `Counter`, `CounterMask`, `SampleAfterValue`, and `Unit`. Optional fields add special programming or sampling behavior: `MSRIndex` and `MSRValue` appear on 21 precise-distribution frontend-retired core events, while `EdgeDetect` and `Invert` appear on selected delivery events. The file contains 45 `cpu_core` entries and 13 `cpu_atom` entries, so the same logical name can have unit-specific encodings, for example `BACLEARS.ANY` and `FRONTEND_RETIRED.ITLB_MISS`.

## Control flow
Perf's pmu-events tooling consumes this JSON as declarative metadata, not executable code. At build time the event table generator validates the array and emits alias tables for the Meteor Lake model. At runtime, `perf list`, `perf stat`, or `perf record` resolve an alias such as `FRONTEND_RETIRED.DSB_MISS` or `IDQ_UOPS_NOT_DELIVERED.CORE`, choose the matching `Unit`, and program the PMU using the provided event code, umask, counter mask, and any required MSR selector.

## Dependencies
The file depends on the Intel Meteor Lake PMU encoding contract for both core classes. It uses frontend concepts from the architecture, including BACLEARS, DSB, MITE, MS decode, IDQ bubbles, instruction-cache tag/data stalls, ITLB misses, and topdown frontend delivery events. The `FRONTEND_RETIRED.*` entries that use MSR `0x3F7` depend on perf support for programming the additional selector state for precise distribution events.

## Integration points
These aliases are consumed by perf's generated event tables for the `arch/x86/meteorlake` platform and are surfaced through perf event names. They provide source events for frontend-bound and fetch-latency/bandwidth metrics in the neighboring Meteor Lake metrics files, while `metricgroups.json` supplies group descriptions for the higher-level metric categories that can reference these event names. The `Unit` field is the main integration boundary on hybrid systems because perf must bind aliases to either `cpu_core` or `cpu_atom` PMUs.

## Risks
Hybrid duplication is the main correctness risk: a logical alias can exist for both `cpu_core` and `cpu_atom` with different encodings or semantics, so consumers must not collapse entries only by `EventName`. Precise events with `MSRIndex`/`MSRValue` require the side MSR programming to be preserved. Frontend-retired events mix stall attribution, branch resteer attribution, and latency-threshold sampling, so ratios are misleading unless event units and sample-after values are understood. Instruction-cache stall events also separate tag/data stall concepts, which can be confused with retired instruction-cache miss attribution.

## Test/build signals
Build signals are valid JSON, successful pmu-events table generation, and no duplicate-alias conflicts after unit scoping. Runtime smoke signals are `perf list` showing Meteor Lake frontend aliases for both hybrid PMUs and simple `perf stat` runs accepting representative names such as `cpu_core/FRONTEND_RETIRED.DSB_MISS/`, `cpu_atom/FRONTEND_RETIRED.ICACHE/`, `cpu_core/IDQ_UOPS_NOT_DELIVERED.CORE/`, and `cpu_core/ICACHE_TAG.STALLS/` on supported hardware.
