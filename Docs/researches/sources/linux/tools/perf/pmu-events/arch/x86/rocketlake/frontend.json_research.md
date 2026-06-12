# Research: sources/linux/tools/perf/pmu-events/arch/x86/rocketlake/frontend.json

## Purpose

`frontend.json` defines Rocket Lake PMU events for frontend delivery, instruction cache behavior, decode path switching, decoded stream buffer usage, MITE usage, microcode sequencer usage, and frontend-retired latency classifications. It supports Linux `perf` diagnostics for fetch, decode, and frontend bottlenecks.

## Important APIs/Data Structures

The file is a JSON array of 39 event descriptor objects. Key fields include `EventName`, `BriefDescription`, optional `PublicDescription`, `EventCode`, `UMask`, `Counter`, `CounterMask`, `MSRIndex`, `MSRValue`, and `SampleAfterValue`.

Major event families are:

- `BACLEARS` and `DECODE`: branch-address clears and length-changing-prefix decode behavior.
- `DSB2MITE_SWITCHES`: transitions and penalty cycles when switching from DSB to MITE.
- `FRONTEND_RETIRED.*`: precise frontend-retired events for DSB misses, ITLB misses, L1I/L2 misses, STLB misses, and latency thresholds from 1 through 512 cycles.
- `ICACHE_16B`, `ICACHE_64B`, `ICACHE_DATA`, and `ICACHE_TAG`: instruction-cache data/tag hits, misses, and stalls.
- `IDQ.*`: DSB, MITE, and microcode-sequencer uop and cycle delivery.
- `IDQ_UOPS_NOT_DELIVERED.*`: frontend underdelivery and zero-uop delivery cycle events.

The `FRONTEND_RETIRED.*` records use `MSRIndex: 0x3F7` with event-specific `MSRValue` qualifiers. Several IDQ cycle events use `CounterMask` to count cycles meeting a delivery threshold.

## Control Flow

The file has no executable control flow. Perf consumes it as follows:

1. Event generation loads the Rocket Lake frontend event list.
2. A selected frontend event resolves to event code, unit mask, counter constraints, threshold qualifiers, and optional MSR programming.
3. The kernel PMU driver programs the event on a compatible counter.
4. Counts feed direct frontend analysis or higher-level top-down metrics for fetch bandwidth, fetch latency, DSB, MITE, and microcode sequencer behavior.

`FRONTEND_RETIRED.*` events require additional MSR qualification, so their runtime programming is more specialized than simple event-code/mask records.

## Dependencies

This file depends on the perf PMU JSON schema, Rocket Lake frontend PMU encodings, and support for `MSRIndex`/`MSRValue`-qualified frontend-retired events. It also depends on perf support for `CounterMask` threshold semantics.

The semantics depend on Rocket Lake hardware structures including DSB, MITE, IDQ, instruction cache tag/data paths, ITLB/STLB, and the microcode sequencer.

## Integration Points

The events integrate with `perf list`, `perf stat`, `perf record`, and Rocket Lake top-down metric formulas. They are central to diagnosing frontend-bound execution, instruction-cache misses, branch resteers, decode penalties, DSB misses, MITE pressure, and microcode-sequencer delivery.

These records also connect to `metricgroups.json` groups such as frontend, fetch bandwidth, fetch latency, DSB, MITE, microcode sequencer, ITLB misses, and icache misses.

## Risks

The main risks are MSR qualifier mistakes and threshold misinterpretation. `FRONTEND_RETIRED.*` records share the same base event code and mask, so `MSRValue` selects the actual frontend-retired condition. Wrong values can silently swap latency buckets or miss causes.

`CounterMask` events count cycles meeting delivery thresholds rather than raw uop totals. Combining these with raw uop events without respecting the different units can produce invalid metrics.

Frontend events are often used in ratios. Missing, duplicated, or misnamed events can degrade top-down analysis without causing hard build failures.

## Test/Build Signals

Useful signals include JSON syntax validation, successful PMU event table generation, and `perf list` showing representative `FRONTEND_RETIRED.*`, `IDQ.*`, `ICACHE_*`, and `IDQ_UOPS_NOT_DELIVERED.*` names. Runtime smoke tests should exercise instruction-cache misses, DSB-friendly loops, MITE-heavy code, and frontend underdelivery metrics on Rocket Lake hardware.
