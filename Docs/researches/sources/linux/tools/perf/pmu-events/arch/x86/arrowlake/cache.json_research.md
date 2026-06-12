# Research: sources/linux/tools/perf/pmu-events/arch/x86/arrowlake/cache.json

## Purpose

`cache.json` is the Arrow Lake cache and memory-hierarchy event table for Linux `perf` PMU events. It defines raw event descriptors for L1D, L2, LLC-prefetch throttling, offcore requests, load/store retired memory categories, software prefetches, and cache-related frontend stalls.

The file is a JSON array of 209 event objects. It is data, not executable code, but it is part of the source contract used by `tools/perf/pmu-events` to generate perf's architecture-specific event lookup tables for Arrow Lake systems.

## Important APIs and Data Structures

Each array element is a perf PMU event descriptor. Important fields include:

- `EventName`: public perf event name, such as `L1D_MISS.LOAD`, `L2_RQSTS.MISS`, `MEM_LOAD_RETIRED.L3_HIT`, `OFFCORE_REQUESTS_OUTSTANDING.ALL_DATA_RD`, and `SW_PREFETCH_ACCESS.T0`.
- `EventCode` and `UMask`: raw event selector values programmed into the PMU.
- `Counter`: allowed programmable counter list. Arrow Lake core events commonly list counters `0-9`; atom and low-power events commonly list `0-7`.
- `Unit`: hybrid PMU unit selector. This table contains `cpu_core`, `cpu_atom`, and `cpu_lowpower` records, and the same `EventName` may legitimately appear with different encodings or descriptions per unit.
- `BriefDescription` and optional `PublicDescription`: short and extended text shown by perf listing and documentation output.
- `SampleAfterValue`: default sampling period hint.
- `CounterMask`: used by a small number of cycle/occupancy events.
- `MSRIndex` and `MSRValue`: present on 26 offcore-response style entries that require extra MSR filter programming.
- `Data_LA`: present on 66 precise load-address capable retired-memory events.

The major event families are `MEM_UOPS_RETIRED`, `MEM_BOUND_STALLS_LOAD`, `MEM_INST_RETIRED`, `MEM_LOAD_UOPS_RETIRED`, `L2_RQSTS`, `L2_LINES_IN`, `OFFCORE_REQUESTS_OUTSTANDING`, `OCR`, and related L1/L2 replacement or miss families.

## Control Flow

There is no local control flow. The effective flow is the perf data pipeline:

1. The pmu-events generator parses this JSON with the other Arrow Lake tables.
2. Each object becomes a selectable perf event scoped by `EventName` and `Unit`.
3. At runtime, perf resolves a user event or metric expression to the correct unit-specific descriptor.
4. Perf programs `EventCode`, `UMask`, `CounterMask`, and any offcore `MSRIndex`/`MSRValue` filters.
5. Counts are sampled or accumulated according to the command mode and `SampleAfterValue`.

The order of entries is not algorithmic, but keeping related families together improves reviewability and helps detect missing unit variants.

## Dependencies

This file depends on the perf PMU JSON schema understood by `tools/perf/pmu-events`. It also depends on Arrow Lake PMU naming conventions for hybrid units and on perf support for offcore-response filter MSRs.

Metric files can depend on these event names indirectly when derived cache, memory-bound, and top-down metrics reference them. The `Data_LA` fields also tie into perf precise event handling where load address sampling is available.

## Integration Points

The table integrates with perf's generated event map for `arch/x86/arrowlake`. User-facing integrations include `perf list`, `perf stat -e <event>`, sampling with named events, and metrics that expand to these raw events.

Hybrid CPU integration is central. A single logical event name may appear for `cpu_core`, `cpu_atom`, and `cpu_lowpower`, but the hardware selector, counter availability, or precise-event behavior can differ. Perf must keep the `Unit` field when matching events to the PMU instance.

Offcore entries integrate with MSR programming through `MSRIndex` and `MSRValue`; these are not plain event-code/umask events and must be handled by the x86 perf offcore machinery.

## Risks

Duplicate `EventName` values are intentional but risky if tooling collapses by name without unit. That would mix core, atom, and low-power encodings.

Offcore and precise load-address events are higher risk than simple counters because they require extra PMU capabilities beyond `EventCode` and `UMask`. Wrong `MSRValue` filters or missing `Data_LA` metadata can produce valid-looking but misleading measurements.

The table includes many overlapping retired-memory and memory-uop families. Renaming one event can break metric expressions elsewhere even if this JSON still parses.

Counter constraints matter. If `Counter`, `CounterMask`, or unit-specific counter ranges are wrong, perf may schedule events onto unsupported counters or fail to group events that should be collectable.

## Test and Build Signals

Useful signals are schema and perf-generation checks:

- `jq 'length' sources/linux/tools/perf/pmu-events/arch/x86/arrowlake/cache.json` reports 209 entries.
- The table contains 154 unique `EventName` values across `cpu_core`, `cpu_atom`, and `cpu_lowpower`.
- No entry is marked deprecated.
- Special-field coverage is 26 `MSRIndex` entries, 66 `Data_LA` entries, and 5 `CounterMask` entries.
- A perf tools build should parse the JSON and generate the Arrow Lake event table without schema, duplicate-key, or unsupported-field failures.
- Runtime smoke checks on matching hardware would include `perf list` showing representative events and `perf stat -e cpu_core/L1D_MISS.LOAD/` or unit-appropriate cache events resolving successfully.
