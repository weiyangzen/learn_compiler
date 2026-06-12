# Research: sources/linux/tools/perf/pmu-events/arch/x86/jaketown/memory.json

## Purpose

This file defines Jaketown x86 core PMU events related to memory behavior for Linux perf's PMU event database. It contains 35 JSON event records covering memory-ordering machine clears, precise retired memory transactions, misaligned memory references, and offcore response breakdowns for LLC misses.

The data is declarative: it does not execute control logic itself, but it supplies event encodings and metadata that perf's PMU event generation and lookup path can turn into user-visible event aliases.

## Important APIs/data structures

The top-level structure is a JSON array of event objects. Important fields are:

- `EventName`: perf-visible symbolic event name, using dotted hardware-family names such as `MEM_TRANS_RETIRED.LOAD_LATENCY_GT_64` and `OFFCORE_RESPONSE.DEMAND_DATA_RD.LLC_MISS.REMOTE_DRAM`.
- `EventCode` and `UMask`: raw PMU selector values. Offcore response entries use paired event codes `0xB7, 0xBB`, while most core events use a single code.
- `MSRIndex` and `MSRValue`: extra model-specific register programming for load-latency threshold events through `0x3F6` and offcore response filter events through `0x1a6,0x1a7`.
- `Counter`: legal programmable counter set. Load latency and precise store records are restricted to counter `3`; most other entries permit `0,1,2,3`.
- `PEBS`: marks precise sampling support for retired memory transaction events.
- `SampleAfterValue`: suggested sampling period for perf.
- `BriefDescription` and `PublicDescription`: short and expanded descriptions used by tooling and user help.

The event families in this file are `MACHINE_CLEARS`, `MEM_TRANS_RETIRED`, `MISALIGN_MEM_REF`, and `OFFCORE_RESPONSE`.

## Control flow

There is no imperative control flow in the file. The effective flow is data-driven:

1. A perf PMU events parser reads the JSON array.
2. Each object becomes one candidate event alias for the Jaketown architecture directory.
3. When a user selects an alias, the generic event fields program the core PMU counters.
4. For entries with `MSRIndex`/`MSRValue`, the selected offcore or latency threshold MSR must also be programmed.
5. For PEBS-capable entries, perf can expose precise sampling behavior when the platform and event constraints allow it.

## Dependencies

The file depends on perf's expected PMU event JSON schema and on Jaketown hardware encoding semantics. It also depends on downstream support for comma-separated event codes and MSR indices, because offcore response events reference both offcore response selectors. The descriptions assume Intel Jaketown terminology for LLC, MLC/L2 prefetches, local and remote DRAM, HITM, hit-forward responses, and memory disambiguation.

## Integration points

This file integrates with the rest of the Jaketown PMU event set under `sources/linux/tools/perf/pmu-events/arch/x86/jaketown/`. It contributes memory and offcore aliases that can be grouped by metric metadata elsewhere, especially names such as `Mem`, `MemOffcore`, `MemoryBW`, `MemoryBound`, `MemoryLat`, `Offcore`, and `Snoop` from the companion metric group map.

The offcore entries are especially sensitive integration points because they combine normal PMU event selection with MSR filters. Their aliases must remain consistent with perf code that knows how to configure OFFCORE_RESPONSE registers.

## Risks

The highest risk is incorrect MSR filter data. A bad `MSRValue` can produce plausible but wrong offcore counts, which is harder to detect than a parse failure. Counter restrictions are another risk: the `MEM_TRANS_RETIRED` latency and precise-store events declare counter `3`, so schedulers that ignore this constraint may fail or multiplex incorrectly.

The file also contains closely related aliases that differ only by threshold, response source, or request type. Copy/paste mistakes in `EventName`, `MSRValue`, or descriptions could silently mislabel measurements. Offcore entries use multi-value strings for `EventCode` and `MSRIndex`; parsers must preserve those strings' intended pair semantics.

## Test/build signals

The file parses as valid JSON with `jq empty`. It contains 35 event records. Useful validation signals include successful perf PMU event table generation, absence of duplicate `EventName` collisions, preservation of counter constraints, and correct handling of `MSRIndex`/`MSRValue` fields for both latency threshold and offcore response aliases.
