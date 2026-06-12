# Research: sources/linux/tools/perf/pmu-events/arch/x86/bonnell/frontend.json

## Purpose

`frontend.json` defines 11 Bonnell front-end events for perf. It covers branch address clears, instruction-cache access/hit/miss behavior, decode stalls, macro-instruction decode classes, and microcode sequencer cycles.

The file supplies raw front-end counters for diagnosing fetch and decode bottlenecks on Bonnell.

## Important APIs and Data Structures

The file is a JSON array of event dictionaries. Fields include `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Counter`, `CounterMask`, and `SampleAfterValue`.

The event families are `BACLEARS`, `CYCLES_ICACHE_MEM_STALLED`, `DECODE_STALL`, `ICACHE`, `MACRO_INSTS`, and `UOPS`.

`DECODE_STALL.IQ_FULL` and `DECODE_STALL.PFB_EMPTY` describe different decode blocking causes. `MACRO_INSTS.ALL_DECODED`, `MACRO_INSTS.CISC_DECODED`, and `MACRO_INSTS.NON_CISC_DECODED` break decoded macro-instructions into classes.

## Control Flow

The JSON contains no executable logic. Perf generation turns the entries into event aliases. Runtime collection programs the event selector fields and optional counter masks on Bonnell PMU counters.

## Dependencies

The table depends on Bonnell PMU encoding, perf event alias generation, and the two generic counters advertised in `counter.json`.

The `CounterMask` field is a dependency for events that count cycles meeting a condition rather than simple occurrences.

## Integration Points

The events integrate with `perf list`, `perf stat -e`, and front-end analysis workflows. They complement `pipeline.json` branch and retirement events by identifying whether pipeline inefficiency starts at fetch, instruction cache, decode queue fullness, or microcode sequencing.

They also integrate with instruction mix analysis through the macro-instruction decode counters.

## Risks

Front-end events often differ only by masks or counter-mask semantics. A wrong `UMask` or `CounterMask` can change the event from an occurrence count to a cycle count or from one stall cause to another.

Instruction-cache hit/miss/access events need consistent interpretation; derived rates will be wrong if the base events are not mutually understood.

## Test and Build Signals

Useful checks include:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/bonnell/frontend.json` reports 11 entries.
- Expected event names include `BACLEARS.ANY`, `ICACHE.ACCESSES`, `ICACHE.HIT`, `ICACHE.MISSES`, and `UOPS.MS_CYCLES`.
- Perf generation should parse entries with and without `CounterMask`.
- Runtime smoke tests should verify `perf list` visibility and collection of a representative instruction-cache event and a decode-stall event on Bonnell hardware.
