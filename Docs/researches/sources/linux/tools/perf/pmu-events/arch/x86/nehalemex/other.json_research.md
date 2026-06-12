# Research: sources/linux/tools/perf/pmu-events/arch/x86/nehalemex/other.json

## Purpose

`other.json` defines 13 miscellaneous Nehalem EX core events for perf. It covers segment-register rename behavior, I/O transactions, load dispatch sources, partial address aliasing, store-buffer drain, snoop responses, and store queue full stall cycles.

The file collects useful events that do not fit cleanly into cache, memory, frontend, pipeline, floating-point, or virtual-memory categories.

## Important APIs and Data Structures

The file is a JSON array of event dictionaries with `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Counter`, and `SampleAfterValue`.

Important families include `LOAD_DISPATCH`, `SNOOP_RESPONSE`, `ES_REG_RENAMES`, `IO_TRANSACTIONS`, `PARTIAL_ADDRESS_ALIAS`, `SB_DRAIN`, `SEG_RENAME_STALLS`, and `SQ_FULL_STALL_CYCLES`.

All entries list programmable counters `0,1,2,3`; there are no PEBS annotations or MSR filters.

## Control Flow

There is no executable control flow. Perf generation maps each object to an alias. Runtime collection programs the event selector and unit mask for the selected miscellaneous core event.

The `LOAD_DISPATCH.*` entries use related masks to distinguish dispatch from the memory ordering buffer, reservation station, delayed reservation-station path, or any source.

## Dependencies

The file depends on Nehalem EX event encodings for miscellaneous core pipeline and coherence behavior. It also depends on the core PMU's generic counters.

It complements `pipeline.json` for stall analysis and `cache.json` or `memory.json` for coherence and store behavior. For example, snoop response events connect cache-coherence observations with offcore and cache-hierarchy events.

## Integration Points

These aliases integrate with `perf stat` when diagnosing less common bottlenecks: load dispatch path selection, store queue fullness, partial address aliasing, segment-register rename stalls, and snoop response classes.

They are often interpreted alongside broader pipeline stall counters and cache/memory events rather than used as primary top-level metrics.

## Risks

Because this file groups unrelated events, consumers should avoid assuming shared semantics across all entries. The only common structure is the PMU record format.

Some events are subtle hardware conditions. For example, `PARTIAL_ADDRESS_ALIAS` and `SEG_RENAME_STALLS` are specific microarchitectural effects and should not be generalized as ordinary cache or branch stalls.

The lack of PEBS means these aliases are mainly aggregate counters; precise attribution is not provided by this table.

## Test and Build Signals

Useful checks include:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/nehalemex/other.json` reports 13 entries.
- Expected families include `LOAD_DISPATCH`, `SNOOP_RESPONSE`, `PARTIAL_ADDRESS_ALIAS`, and `SQ_FULL_STALL_CYCLES`.
- Every entry has counters `0,1,2,3`.
- No entry should require `PEBS`, `MSRIndex`, or `MSRValue`.
- Perf generation should expose the aliases without treating them as a single metric family.
