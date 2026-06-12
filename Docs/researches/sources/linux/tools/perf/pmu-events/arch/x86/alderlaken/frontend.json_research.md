# Research: sources/linux/tools/perf/pmu-events/arch/x86/alderlaken/frontend.json

## Purpose
Defines three Alder Lake-N frontend events: BACLEARS.ANY, ICACHE.ACCESSES, and ICACHE.MISSES. Together they capture branch address clear activity and instruction-cache access/miss behavior.

## Important APIs/data structures
The top-level structure is a JSON array with 3 entries. 3 entries define raw PMU aliases with `EventName`; representative names include `BACLEARS.ANY`, `ICACHE.ACCESSES`, `ICACHE.MISSES`. Observed fields are `BriefDescription`, `Counter`, `EventCode`, `EventName`, `PublicDescription`, `SampleAfterValue`, `UMask`.

## Control flow
Perf treats the file as raw event metadata. The aliases are resolved during event parsing and programmed as core PMU events when requested directly or through metrics.

## Dependencies
Depends on branch/frontend PMU encodings for BACLEARS and ICACHE events. Topdown frontend-bound metrics can use these events as supporting evidence even when the formulas live in adln-metrics.json.

## Integration points
Complements pipeline branch events and cache IFETCH stall events by exposing direct frontend access and miss counters.

## Risks
The file is intentionally sparse, so consumers should not assume it is a complete frontend taxonomy. ICACHE misses do not by themselves identify whether stalls resolved in L2, LLC, or memory.

## Test/build signals
Build signals are JSON validity and alias generation. Runtime signals are perf list entries and nonzero ICACHE counters on instruction-cache-sensitive workloads.
