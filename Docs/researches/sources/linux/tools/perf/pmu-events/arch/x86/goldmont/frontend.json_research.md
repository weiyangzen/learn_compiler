# Research: sources/linux/tools/perf/pmu-events/arch/x86/goldmont/frontend.json

## Purpose

`frontend.json` defines eight Goldmont core PMU aliases for frontend fetch, decode, instruction-cache, and branch address clear behavior. It helps perf users diagnose instruction delivery stalls, instruction-cache effectiveness, decode restrictions, and branch prediction recovery events.

## Important APIs/data structures

The file is a JSON array of event objects. Observed fields are `BriefDescription`, `PublicDescription`, `EventName`, `EventCode`, `UMask`, `Counter`, and `SampleAfterValue`.

The aliases are:

- `BACLEARS.ALL`, `BACLEARS.COND`, and `BACLEARS.RETURN` for branch address clear events.
- `DECODE_RESTRICTION.PREDECODE_WRONG` for decode restriction related to wrong predecode information.
- `ICACHE.ACCESSES`, `ICACHE.HIT`, and `ICACHE.MISSES` for instruction-cache activity.
- `MS_DECODED.MS_ENTRY` for microcode sequencer decoded entries.

## Control flow

There is no procedural flow. Perf imports the event objects, generates aliases, and programs core PMU counters from `EventCode` and `UMask` when a user selects an alias. Related aliases share event families through naming and masks rather than through executable logic.

## Dependencies

The file depends on the perf PMU event schema, Goldmont model selection, and hardware definitions for BACLEAR, decode restriction, instruction-cache, and microcode sequencer events. The counter constraints must match Goldmont core PMU capabilities.

## Integration points

These aliases integrate with Goldmont cache and pipeline analysis. `ICACHE.*` and `FETCH_STALL.*` events from other files can be combined to distinguish cache misses from other fetch stalls. `BACLEARS.*` and `MS_DECODED.MS_ENTRY` can be paired with branch or uop events to explain frontend bubbles and microcode-heavy instruction streams.

## Risks

Branch address clear events are recovery signals and should not be treated as exact branch-mispredict counts without understanding Goldmont semantics. `ICACHE.HIT` and `ICACHE.MISSES` are useful only when compared against access counts and workload instruction footprint. Microcode sequencer entries can be caused by several instruction classes, so the alias identifies frontend behavior but not the source instruction by itself.

## Test/build signals

Structural validation should parse the JSON and confirm eight event objects. Build validation is perf event-table generation. Runtime validation should check `perf list` for `BACLEARS.*`, `ICACHE.*`, `DECODE_RESTRICTION.PREDECODE_WRONG`, and `MS_DECODED.MS_ENTRY`, then run representative branch-heavy and instruction-cache-sensitive workloads on Goldmont hardware.
