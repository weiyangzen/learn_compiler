# Research: sources/linux/tools/perf/pmu-events/arch/x86/bonnell/cache.json

## Purpose

`cache.json` defines 93 Bonnell cache and L2 bus-interface events for perf. It covers L1 data cache references, L2 request states, L2 instruction fetches, L2 loads and stores, line fills and writebacks, lock traffic, rejected bus-queue requests, and retired memory-load cache outcomes.

The file provides raw cache event aliases for older Bonnell-family x86 PMUs.

## Important APIs and Data Structures

The file is a JSON array of event dictionaries. Entries use `EventName`, `EventCode`, `UMask`, `BriefDescription`, `Counter`, and `SampleAfterValue`. Unlike the Arrow Lake files, these entries do not carry a `Unit` field; they target the Bonnell core PMU implied by the architecture directory.

Important event families include `L1D_CACHE`, `L2_DATA_RQSTS`, `L2_IFETCH`, `L2_LD`, `L2_LD_IFETCH`, `L2_LINES_IN`, `L2_LINES_OUT`, `L2_LOCK`, `L2_REJECT_BUSQ`, `L2_RQSTS`, `L2_ST`, and `MEM_LOAD_RETIRED`.

Many L2 events encode MESI state variants through the event name suffixes `M_STATE`, `E_STATE`, `S_STATE`, `I_STATE`, and `MESI`.

## Control Flow

There is no executable control flow. Perf's pmu-events generator parses the JSON and emits named event descriptors for the Bonnell PMU. Runtime collection maps the selected event name to its event code and mask, programs one of the available generic counters, and reports the count.

## Dependencies

The file depends on perf's Bonnell architecture matching and PMU encoding support. It also depends on Bonnell counter constraints, because entries commonly list `Counter: 0,1`.

Metrics and user workflows that analyze cache behavior depend on the event names and state suffixes remaining stable.

## Integration Points

The table integrates with `perf list` and `perf stat -e` for Bonnell systems. It supplies the cache-side source events for any derived Bonnell metrics outside this file.

The lack of an explicit `Unit` field is part of the older table style; integration relies on the `arch/x86/bonnell` directory mapping rather than per-event PMU unit names.

## Risks

The main risk is state-mask drift. Many events share a base family and differ only by the `UMask` that selects MESI state, demand versus prefetch, or read versus write behavior. A mask typo can produce valid but semantically wrong cache counts.

Because the table targets an older PMU with only two generic counters, event combinations may fail to schedule even when individual events are valid. Users should distinguish scheduling failures from absent event definitions.

## Test and Build Signals

Useful validation signals include:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/bonnell/cache.json` reports 93 entries.
- The file has no `Unit` fields, matching the legacy Bonnell table style.
- Expected families include `L1D_CACHE`, `L2_LD`, `L2_RQSTS`, `L2_REJECT_BUSQ`, and `MEM_LOAD_RETIRED`.
- Perf generation should parse all entries and expose event aliases for Bonnell.
- Runtime smoke testing on matching hardware should verify `perf list` visibility and simple collection of representative L1 and L2 events.
