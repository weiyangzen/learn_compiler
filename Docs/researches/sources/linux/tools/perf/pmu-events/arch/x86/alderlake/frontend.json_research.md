# Research: sources/linux/tools/perf/pmu-events/arch/x86/alderlake/frontend.json

## Purpose

`frontend.json` defines Alder Lake front-end PMU events for branch-address clears, decode stalls, DSB-to-MITE switching, retired front-end latency reasons, instruction cache activity, and instruction delivery queue behavior. It supports perf analysis of fetch, decode, instruction-cache, decoded-stream-buffer, microcode-sequencer, and top-down front-end bottlenecks.

The file contains 46 event records and 45 unique event names. The duplicated `BACLEARS.ANY` records reflect different unit-specific meanings or encodings.

## Important APIs and Data Structures

The file is a JSON array of event records. Standard fields include `EventName`, `BriefDescription`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, and `Unit`.

Important optional fields include:

- `PublicDescription`: more complete user documentation for selected front-end events.
- `MSRIndex` and `MSRValue`: used for `FRONTEND_RETIRED.*` events that require precise front-end retirement filtering through MSR `0x3F7`.
- `CounterMask`, `EdgeDetect`, and `Invert`: used for cycle, threshold, or period-style events such as IDQ delivery and DSB/MITE cycle qualifiers.

Main event families include `BACLEARS`, `DECODE`, `DSB2MITE_SWITCHES`, `FRONTEND_RETIRED`, `ICACHE`, `ICACHE_DATA`, `ICACHE_TAG`, `IDQ`, `IDQ_BUBBLES`, and `IDQ_UOPS_NOT_DELIVERED`.

## Control Flow

This is declarative event metadata. The effective flow is:

1. Perf's pmu-events generator reads the JSON array.
2. Generated aliases expose these events under the Alder Lake `cpu_core` or `cpu_atom` units.
3. Runtime selections program raw event select and umask fields.
4. Events with `MSRIndex`/`MSRValue` additionally program the front-end retirement MSR selector.
5. Counter-mask, edge, and invert fields alter whether perf counts cycles, qualified cycles, or edge transitions.

The file itself does not order or aggregate events; metrics do that elsewhere.

## Dependencies

The file depends on x86 perf support for hybrid PMUs and precise front-end retirement MSR filters. `FRONTEND_RETIRED.*` records rely on `MSRIndex` `0x3F7`, so perf must understand how to program and multiplex that selector safely.

Top-down and front-end metric expressions depend on stable event names such as `IDQ_UOPS_NOT_DELIVERED.CORE`, `ICACHE_DATA.STALLS`, `DSB2MITE_SWITCHES.PENALTY_CYCLES`, and `FRONTEND_RETIRED.LATENCY_GE_*`.

## Integration Points

The records integrate with `perf list`, direct `perf stat` event counting, and metric groups such as front-end bound, fetch bandwidth, fetch latency, DSB, MITE, ITLB miss, and icache miss analysis.

Hybrid integration is central: some front-end events are available on `cpu_core`, some on `cpu_atom`, and some names can appear in both contexts. The `Unit` field must be preserved through generation and runtime selection.

The `FRONTEND_RETIRED` records integrate with precise event sampling and top-down level analysis because they attribute retired operations to front-end latency buckets and miss causes.

## Risks

MSR-backed event selectors are fragile. If `MSRValue` is wrong for a `FRONTEND_RETIRED.*` bucket, perf can collect a plausible but semantically different count.

Cycle qualification fields such as `CounterMask`, `EdgeDetect`, and `Invert` affect interpretation. Dropping any of them during conversion can turn a stall-period event into a raw occurrence count.

The duplicate `BACLEARS.ANY` name must not be collapsed without checking `Unit` and description. Hybrid systems need both PMU-specific records.

## Test and Build Signals

Validation signals include:

- `jq empty sources/linux/tools/perf/pmu-events/arch/x86/alderlake/frontend.json` succeeds.
- The file contains 46 records and 45 unique event names.
- Units are only `cpu_core` and `cpu_atom`.
- `FRONTEND_RETIRED.*` entries carry `MSRIndex`/`MSRValue` metadata.
- Counter qualifier fields appear on IDQ, icache, and switch events and should survive generated-table output.
- Runtime smoke checks should show representative aliases such as `DECODE.LCP`, `DSB2MITE_SWITCHES.PENALTY_CYCLES`, `FRONTEND_RETIRED.L1I_MISS`, and `IDQ_UOPS_NOT_DELIVERED.CORE`.
