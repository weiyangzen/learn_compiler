# Research: sources/linux/tools/perf/pmu-events/arch/x86/alderlake/cache.json

## Purpose

`cache.json` is the Alder Lake cache and cache-adjacent PMU event table for Linux `perf`. It defines 150 event records used to expose L1D, L2, LLC, offcore response, memory-load retirement, store retirement, prefetch, and cache-stall counters through perf's generated PMU event database.

The file is particularly important for hybrid Alder Lake support because entries are scoped by `Unit` to either `cpu_core` or `cpu_atom`. Several event names appear more than once with different unit, counter, or encoding metadata, so the event name alone is not the complete identity.

## Important APIs and Data Structures

The data structure is a JSON array of event dictionaries. The required public-facing fields are `EventName`, `BriefDescription`, `EventCode`, `UMask`, `Counter`, `Unit`, and usually `SampleAfterValue`.

Important optional fields include:

- `PublicDescription`: longer documentation for selected events.
- `CounterMask` and `EdgeDetect`: qualifiers for threshold or edge-counting events such as pending-miss cycle/period events.
- `MSRIndex` and `MSRValue`: offcore-response configuration for `OCR.*` and selected latency events, using MSRs such as `0x1a6`, `0x1a7`, and `0x3F6`.
- `Data_LA`: marks precise data linear-address capable retired memory events.
- `Deprecated`: marks replacement guidance, for example `L1D_PEND_MISS.L2_STALL`.
- `Errata`: attaches hardware errata notes to selected events.

The main event families are `L1D`, `L1D_PEND_MISS`, `L2_LINES_IN`, `L2_LINES_OUT`, `L2_REQUEST`, `L2_RQSTS`, `L2_TRANS`, `LONGEST_LAT_CACHE`, `MEM_BOUND_STALLS`, `MEM_INST_RETIRED`, `MEM_LOAD_*`, `MEM_STORE_RETIRED`, `MEM_UOPS_RETIRED`, `OCR`, `OFFCORE_REQUESTS`, `OFFCORE_REQUESTS_OUTSTANDING`, `SQ_MISC`, `SW_PREFETCH_ACCESS`, and `TOPDOWN_FE_BOUND`.

## Control Flow

This file has no executable control flow. Its operational flow is data driven:

1. Perf's pmu-events tooling parses the JSON array during table generation.
2. Each event record is converted into a selectable perf event alias for the matching Alder Lake PMU unit.
3. At runtime, perf resolves user selections such as cache events or metrics that reference these events.
4. For ordinary programmable events, perf programs `EventCode`, `UMask`, counter masks, and edge flags.
5. For offcore and load-latency events, perf also programs the referenced MSR selector value before collecting counts.

Duplicate event names are resolved by the generated PMU unit context and associated encoding, not by array order alone.

## Dependencies

The file depends on the perf pmu-events JSON schema and the x86 perf event parser's support for raw event fields, fixed counter lists, counter masks, edge detection, PEBS/data address flags, and offcore response MSR programming.

It also depends on Alder Lake PMU unit names. `cpu_core` entries describe Golden Cove core events, while `cpu_atom` entries describe Gracemont atom events. The `OCR.*` records depend on offcore-response MSR encodings, and `MEM_*_LOAD_LATENCY_*` records depend on load-latency MSR encodings.

Metrics in neighboring Alder Lake metric files can reference these event names, so renaming or deleting entries can break derived metric expressions even if the JSON remains valid.

## Integration Points

The generated event table is consumed by `perf list`, `perf stat`, `perf record`, and by perf metric expressions for cache, memory-bound, offcore, and top-down analysis. The `Unit` field is the main integration point with hybrid PMU selection: users and metric expressions can target `cpu_core@...@` or `cpu_atom@...@` forms.

The offcore response records integrate with x86 model-specific offcore programming. The `Data_LA` records integrate with precise sampling workflows that need a sampled data address. Deprecated entries integrate with compatibility behavior by preserving old names while steering users to replacement events.

## Risks

The largest risk is incorrect hybrid scoping. A valid-looking event can be wrong if an Atom event is exposed on the Core PMU or vice versa.

Duplicate names such as `L2_REQUEST.ALL`, `L2_REQUEST.MISS`, `LONGEST_LAT_CACHE.*`, and several `OCR.*` records require consumers to preserve unit-specific metadata. Deduplicating by `EventName` would lose valid entries.

Offcore MSR fields are sensitive. A typo in `MSRIndex` or `MSRValue` can produce counts for a different response class while still passing JSON validation.

Deprecated entries should remain visible for compatibility, but metrics should prefer the replacement names. Removing them could break existing scripts; using them in new metrics can preserve obsolete semantics.

## Test and Build Signals

Useful validation signals are schema and generation checks:

- `jq empty sources/linux/tools/perf/pmu-events/arch/x86/alderlake/cache.json` succeeds.
- The file contains 150 event records and 141 unique `EventName` values.
- Units are limited to `cpu_core` and `cpu_atom`.
- Optional metadata includes two deprecated entries, multiple `Data_LA` records, and offcore/load-latency MSR records.
- A perf build should regenerate PMU tables without JSON parse errors, duplicate-handling failures, or unknown field errors.
- Runtime smoke checks on Alder Lake hardware should show representative events such as `L1D.REPLACEMENT`, `L2_RQSTS.ALL_DEMAND_DATA_RD`, `MEM_LOAD_RETIRED.L3_MISS`, and `OCR.DEMAND_DATA_RD.ANY_RESPONSE` in `perf list`.
