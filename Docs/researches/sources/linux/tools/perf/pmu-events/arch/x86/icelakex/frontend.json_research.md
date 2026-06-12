# Research: sources/linux/tools/perf/pmu-events/arch/x86/icelakex/frontend.json

## Purpose

`frontend.json` defines Ice Lake Xeon core PMU events for instruction fetch, decode, uop-cache, and frontend delivery behavior. It gives perf named events for branch-address clears, length-changing-prefix decode stalls, DSB-to-MITE transitions, frontend-retired stall attribution, instruction-cache tag/data stalls, IDQ delivery paths, microcode sequencer activity, and frontend under-delivery.

## Important APIs and Data Structures

- The file is a JSON array of 38 event objects.
- Standard fields include `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, `PublicDescription`, and `SampleAfterValue`.
- Semantic modifiers include `CounterMask`, `EdgeDetect`, `Invert`, `MSRIndex`, and `MSRValue`.
- Event families include `BACLEARS`, `DECODE`, `DSB2MITE_SWITCHES`, `FRONTEND_RETIRED`, `ICACHE_16B`, `ICACHE_64B`, `ICACHE_DATA`, `ICACHE_TAG`, `IDQ`, and `IDQ_UOPS_NOT_DELIVERED`.
- `FRONTEND_RETIRED.*` events share event code `0xc6` and use `MSRIndex: 0x3F7` with different `MSRValue` filters for DSB, ITLB, L1I, L2, STLB, and frontend-latency classifications.
- `IDQ_UOPS_NOT_DELIVERED.CYCLES_FE_WAS_OK` combines `CounterMask: 1` with `Invert: 1`, making it a qualified cycle condition rather than a simple under-delivery count.

## Control Flow

This is declarative PMU metadata. Perf's build tooling converts the JSON into Ice Lake Xeon event lookup records. At runtime, perf resolves a symbolic event name to its event select, umask, counter set, optional counter-mask or inversion settings, and optional frontend MSR filter before programming the core PMU.

The diagnostic flow starts with frontend under-delivery and then separates potential causes. `IDQ_UOPS_NOT_DELIVERED.*` events indicate delivery shortfall, `IDQ.*` events identify whether uops came from DSB, MITE, or microcode sequencer paths, `DSB2MITE_SWITCHES.*` shows path transitions, `ICACHE_*` and `ICACHE_TAG/DATA` events describe fetch-cache stalls, and `FRONTEND_RETIRED.*` attributes retired instructions to frontend misses or latency thresholds.

## Dependencies

The definitions depend on Ice Lake Xeon frontend PMU encodings, perf support for counter masks, edge detection, inversion, and programming the frontend-retired MSR filter at `0x3F7`. They also depend on the `core` counter inventory from `icelakex/counter.json`; some events are constrained to counters `0,1,2,3`, while frontend-retired and several IDQ under-delivery events can use counters `0` through `7`. Derived metrics for top-down frontend analysis depend on the exact event names.

## Integration Points

These events integrate with `perf list`, direct `perf stat`/`perf record` use, and Ice Lake Xeon top-down metrics. They connect naturally to virtual-memory events for ITLB/STLB misses, cache events for instruction and data locality side effects, branch events for resteer behavior, and pipeline metrics for frontend-bound versus backend-bound attribution. The `FRONTEND_RETIRED.*` MSR-filtered events are important for higher-level latency bucket metrics.

## Risks

Incorrect `MSRValue` programming would make `FRONTEND_RETIRED.*` events count the wrong frontend-retired classification even if the base event code is valid. `CounterMask`, `EdgeDetect`, and `Invert` fields change event semantics and can be mishandled by tools that expect simple incrementing counters. Frontend events are also sensitive to SMT, microcode assists, code alignment, DSB residency, and branch recovery, so interpreting one event in isolation can be misleading. Event renames would break metric formulas that reference the symbolic names.

## Test and Build Signals

Build signals include valid JSON and successful generation of Ice Lake Xeon PMU event tables. Runtime checks should verify `perf list` contains the `BACLEARS`, `DSB2MITE_SWITCHES`, `FRONTEND_RETIRED`, `ICACHE`, `IDQ`, and `IDQ_UOPS_NOT_DELIVERED` families. Representative `perf stat -e` checks include `BACLEARS.ANY`, `DSB2MITE_SWITCHES.COUNT`, `FRONTEND_RETIRED.L1I_MISS`, `IDQ.DSB_UOPS`, `IDQ.MITE_UOPS`, and `IDQ_UOPS_NOT_DELIVERED.CORE`. Tight loops, large instruction footprints, and branch-heavy workloads should produce distinguishable DSB, MITE, ICACHE, and under-delivery behavior.
