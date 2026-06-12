# Research: sources/linux/tools/perf/pmu-events/arch/x86/knightslanding/frontend.json

## Purpose

`frontend.json` defines Knights Landing core PMU events for branch-address clears, instruction-cache activity, and microcode sequencer entry. It gives perf a compact frontend-focused event set for diagnosing fetch, prediction, and decode-side behavior.

## Important APIs and Data Structures

- The file is a JSON array with seven event records.
- The event fields are `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Counter`, and `SampleAfterValue`.
- `BACLEARS.ALL`, `BACLEARS.COND`, and `BACLEARS.RETURN` share `EventCode` `0xE6` and distinguish all branch address clears, conditional clears, and return clears through umasks.
- `ICACHE.ACCESSES`, `ICACHE.HIT`, and `ICACHE.MISSES` share `EventCode` `0x80` with different umasks for instruction-cache lookup accounting.
- `MS_DECODED.MS_ENTRY` uses `EventCode` `0xE7`, `UMask` `0x1`, and counts decoder delivery of a microcode-sequencer entry.
- All events are constrained to counters `0,1`.

## Control Flow

The file is declarative. Perf imports these entries into generated PMU tables, then resolves frontend event names to event select and umask programming. Conceptually, the branch-address-clear events describe prediction/fetch redirection events, the instruction-cache events describe access and hit/miss outcomes, and the microcode sequencer event marks decode delivery of microcoded instruction flows.

## Dependencies

The records depend on Knights Landing core PMU encodings for `BACLEARS`, `ICACHE`, and `MS_DECODED`, plus the two generic core counters declared in `counter.json`. These event names are independent records but semantically related: hit/miss/access ratios only make sense when the relevant instruction-cache events are measured under comparable scheduling conditions.

## Integration Points

The events appear through perf's named-event interface and can be combined with `cache.json`'s `FETCH_STALL.ICACHE_FILL_PENDING_CYCLES` for instruction-cache miss impact, or with `pipeline.json` branch-retirement and branch-misprediction events for frontend control-flow diagnostics.

## Risks

The small number of generic counters means simultaneous ratios may be multiplexed unless event groups are chosen carefully. `ICACHE.ACCESSES`, `ICACHE.HIT`, and `ICACHE.MISSES` must not be mixed from different runs without acknowledging workload variance. `BACLEARS` counts branch-address-clear events rather than retired mispredictions, so it should not be treated as equivalent to the retired branch miss events in `pipeline.json`.

## Test and Build Signals

`jq empty` validates the file as JSON. Build signals include successful event table generation and `perf list` entries for `BACLEARS.*`, `ICACHE.*`, and `MS_DECODED.MS_ENTRY`. Runtime checks should include `perf stat` on instruction-heavy and branch-heavy workloads, with `ICACHE.MISSES` and `FETCH_STALL.ICACHE_FILL_PENDING_CYCLES` showing plausible correlation when instruction-cache pressure is induced.
