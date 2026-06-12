# Research: sources/linux/tools/perf/pmu-events/arch/x86/snowridgex/frontend.json

## Purpose

This JSON file defines Snow Ridge frontend PMU events for branch-address clears, decode restrictions, and instruction-cache accesses. It supports diagnosis of frontend delivery problems caused by BTB correction, wrong predecode information, and instruction-cache hit or miss behavior.

The file contains nine event records.

## Important APIs/Data Structures

The file is a JSON array of event objects with `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, and optional `PublicDescription`. All events target generic core counters `0,1,2,3`.

The principal event families are `BACLEARS.*`, `DECODE_RESTRICTION.PREDECODE_WRONG`, and `ICACHE.*`. `BACLEARS.ANY` aggregates branch-address clears across branch types, while `BACLEARS.COND`, `.INDIRECT`, `.RETURN`, and `.UNCOND` split the cause by conditional jumps, indirect branches, returns, and direct unconditional jumps. `ICACHE.ACCESSES`, `ICACHE.HIT`, and `ICACHE.MISSES` expose instruction-cache request outcomes.

## Control Flow

There is no executable control flow in the JSON. Perf's pmu-events generator converts each record into symbolic event metadata. Runtime selection resolves a name such as `BACLEARS.INDIRECT` or `ICACHE.MISSES` to event code `0xe6` or `0x80` plus the appropriate umask.

A typical frontend analysis starts with aggregate frontend-bound symptoms, then uses `ICACHE.*` to identify instruction-cache pressure, `BACLEARS.*` to identify branch target correction pressure, and `DECODE_RESTRICTION.PREDECODE_WRONG` to isolate decode throughput reduction from wrong instruction-length prediction.

## Dependencies

The records depend on Snow Ridge core PMU frontend encodings. `BACLEARS` semantics depend on the branch target buffer and later branch predictors; the instruction-cache events depend on Snow Ridge's definition of new cache-line or byte-chunk accesses.

The file depends on perf's standard event JSON schema and on the Snow Ridge core PMU exposing four generic programmable counters.

## Integration Points

The file integrates with `perf list`, `perf stat`, and frontend bottleneck analysis. `ICACHE.MISSES` can be correlated with cache and virtual-memory events when instruction fetches miss in cache or require ITLB walks. `BACLEARS.*` can be correlated with retired branch events and pipeline recovery events to distinguish predictor correction from retired misprediction counts.

The frontend catalog also complements `cache.json`, which includes `TOPDOWN_FE_BOUND.ICACHE` and memory-bound instruction-fetch stall events.

## Risks

`BACLEARS.*` counts branch-address-clear events where BTB prediction or absence of prediction was corrected later in the frontend. It is not the same as retired branch mispredictions, so rates must be labeled carefully.

Instruction-cache access counting is based on new cache-line accesses and non-sequential byte chunks, not every fetch byte or instruction. Comparing `ICACHE.ACCESSES`, `.HIT`, and `.MISSES` requires preserving that granularity.

## Test/Build Signals

The file parsed as a JSON array with nine records. Observed event families are `BACLEARS`, `DECODE_RESTRICTION`, and `ICACHE`, with common keys `BriefDescription`, `Counter`, `EventCode`, `EventName`, `PublicDescription`, `SampleAfterValue`, and `UMask`.

Validation should confirm pmu-events generation succeeds and that representative names such as `BACLEARS.ANY`, `BACLEARS.RETURN`, `DECODE_RESTRICTION.PREDECODE_WRONG`, `ICACHE.ACCESSES`, and `ICACHE.MISSES` are visible for Snow Ridge.
