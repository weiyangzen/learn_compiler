# Research: sources/linux/tools/perf/pmu-events/arch/x86/westmereex/cache.json

## Purpose

This file is a Westmere-EX PMU event catalog for cache and cache-adjacent memory hierarchy behavior used by Linux `perf`'s pmu-events generation pipeline. It describes 324 event aliases covering L1D/L1I, L2 data/request/writeback activity, longest-latency cache references, retired memory-load cache outcomes, uncore-retired memory behavior, offcore requests, offcore responses, store queue events, and store blocking conditions.

## Important APIs/Data Structures

The file is a JSON array of event records. The core data contract is declarative: each object maps a user-visible `EventName` to hardware programming fields such as `EventCode`, `UMask`, `Counter`, and `SampleAfterValue`, plus descriptive text in `BriefDescription`.

Important fields present in this file include:

- `EventName`: perf event alias, for example `L1D.REPL`, `L2_RQSTS.MISS`, `MEM_LOAD_RETIRED.L3_MISS`, and many `OFFCORE_RESPONSE.*` variants.
- `EventCode` and `UMask`: the architectural/raw PMU selector pair.
- `Counter`: which programmable counters can host the event, including restricted cases such as offcore events pinned to counter `0`, `1`, or `2`.
- `SampleAfterValue`: default sampling period hint used by perf tooling.
- `PEBS`: marks precise-event support for selected retired memory-load events.
- `MSRIndex` and `MSRValue`: extra model-specific register programming, especially latency-threshold events through `0x3F6` and offcore response filters through `0x1A6`/`0x1A7`.
- `CounterMask`: threshold-style PMU configuration for selected occupancy/not-empty events.

## Control Flow

There is no executable control flow in this source file. Runtime behavior is provided by the perf pmu-events tooling that parses the JSON array, validates the fields, emits generated tables, and later maps perf event names to raw PMU encodings. The logical flow inside the data is grouping by event family: base cache events first, then L2 families, retired memory/cache-outcome events, offcore request/response matrices, and queue/blocking signals.

## Dependencies

The file depends on the perf pmu-events JSON schema and on Westmere-EX PMU semantics. The `OFFCORE_RESPONSE.*` records depend on correct pairing between `EventCode`/`UMask` and `MSRIndex`/`MSRValue`; without the MSR selector, the raw event is incomplete. PEBS-marked events depend on kernel/perf support for precise sampling on this CPU model.

## Integration Points

This JSON is integrated by the Linux perf event table generator under `tools/perf/pmu-events`. Users see the aliases via perf event lookup for Westmere-EX systems. It complements neighboring category files in the same directory: `memory.json` contains more DRAM/offcore response coverage, `virtual-memory.json` covers TLB events, and `counter.json` defines the core counter inventory that constrains schedulability.

## Risks

The main risk is hardware-programming drift: offcore and latency-threshold events require exact MSR fields, and a typo can produce plausible-looking but wrong measurements. Counter restrictions are also high-risk because perf scheduling may silently fail or multiplex poorly if an event is declared on counters it cannot use. The file contains many combinatorial `OFFCORE_RESPONSE.*` variants, so duplicate, missing, or misnamed aliases are easy to introduce during updates.

## Test/Build Signals

Useful validation signals include JSON parse success, pmu-events generator success, and perf tests that verify event alias resolution for Westmere-EX. Additional focused checks should confirm every record has `EventName`, `EventCode`, `UMask`, and `BriefDescription`, that `MSRIndex` records also carry the intended selector semantics, and that event names remain unique within the file.
