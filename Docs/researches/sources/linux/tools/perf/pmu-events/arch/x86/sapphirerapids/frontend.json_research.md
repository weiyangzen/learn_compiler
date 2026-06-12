# Research: sources/linux/tools/perf/pmu-events/arch/x86/sapphirerapids/frontend.json

## Purpose
This JSON file defines Sapphire Rapids PMU events for front-end delivery, decode, instruction-cache stalls, DSB/MITE/microcode-sequencer delivery, branch-address clears, and top-down front-end latency sampling. It supplies perf with named events for diagnosing instruction fetch, decode, and uop delivery bottlenecks.

## Important APIs/data structures
The file is a JSON array of 43 event objects. The common schema fields are `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, `PublicDescription`, and `SampleAfterValue`. Some entries use `CounterMask`, `Invert`, `EdgeDetect`, `MSRIndex`, or `MSRValue`.

Important families include `BACLEARS.ANY`, `DECODE.*`, `DSB2MITE_SWITCHES.PENALTY_CYCLES`, `FRONTEND_RETIRED.*`, `ICACHE_DATA.*`, `ICACHE_TAG.*`, `IDQ.*`, `IDQ_BUBBLES.*`, and `IDQ_UOPS_NOT_DELIVERED.*`. The `FRONTEND_RETIRED.LATENCY_GE_*` series uses thresholded latency-style names from 1 through 512 cycles.

## Control flow
The file is declarative. The generation flow converts each object into a named event table entry. Runtime event selection programs the event code, unit mask, and any required modifiers into core PMU counters. Aliased events such as `IDQ_UOPS_NOT_DELIVERED.CYCLES_FE_WAS_OK` rely on the same encoding style as related IDQ bubble events, including inversion and counter-mask behavior.

## Dependencies
The entries depend on Sapphire Rapids definitions for IDQ, DSB, MITE, MS, icache, and front-end-retired precise events. The schema also depends on perf support for modifiers such as `Invert` and `CounterMask`, and on correct programming of any MSR-filtered events.

## Integration points
These events feed top-down front-end metrics and groups such as `Frontend`, `FetchBW`, `FetchLat`, `DSB`, `DSBmiss`, `IcMiss`, `MicroSeq`, `tma_fetch_bandwidth_group`, `tma_fetch_latency_group`, `tma_icache_misses_group`, and `tma_mite_group`. They complement branch and uop pipeline events in `pipeline.json` when separating front-end starvation from back-end stalls.

## Risks
Front-end events often have subtle SMT and delivery-width semantics, so interpreting per-thread versus per-core counts incorrectly can distort bottleneck analysis. Thresholded `FRONTEND_RETIRED.LATENCY_GE_*` events can overlap by design, making naive summation invalid. Alias-style events with `Invert` and `CounterMask` are sensitive to generator handling; a schema regression could silently invert the meaning of a metric.

## Test/build signals
The file should pass JSON parsing and pmu-events generation. Runtime checks should verify `perf list` entries for `IDQ_UOPS_NOT_DELIVERED.CORE`, `FRONTEND_RETIRED.L1I_MISS`, and `DSB2MITE_SWITCHES.PENALTY_CYCLES`. Metric checks should ensure top-down front-end metric formulas resolve these events and do not fail due to unsupported counter-mask or invert modifiers.
