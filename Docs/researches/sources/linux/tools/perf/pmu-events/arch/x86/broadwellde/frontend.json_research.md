# Research: sources/linux/tools/perf/pmu-events/arch/x86/broadwellde/frontend.json

## Purpose

`frontend.json` defines Broadwell-DE PMU events for instruction-fetch and frontend delivery behavior. It covers branch-address clears, DSB-to-MITE switching, instruction cache hits/misses/stalls, IDQ delivery from DSB/MITE/MS/LSD paths, and cycles where the frontend under-delivers uops.

## Important APIs and Data Structures

- The file is a JSON array of 28 event objects.
- Standard event fields include `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, `PublicDescription`, and `SampleAfterValue`.
- Modifiers include `CounterMask`, `EdgeDetect`, and `Invert` for cycle-qualified or threshold-style events.
- Event families are `BACLEARS`, `DSB2MITE_SWITCHES`, `ICACHE`, `IDQ`, and `IDQ_UOPS_NOT_DELIVERED`.
- Representative events include `ICACHE.MISSES`, `ICACHE.IFDATA_STALL`, `IDQ.ALL_DSB_CYCLES_ANY_UOPS`, `IDQ.ALL_MITE_CYCLES_ANY_UOPS`, and `IDQ_UOPS_NOT_DELIVERED.CORE`.

## Control Flow

The file has declarative rather than procedural control flow. Perf generates lookup records from the JSON and later programs counters for requested frontend events. Derived metrics consume these events to quantify top-down frontend bound, fetch latency, fetch bandwidth, DSB coverage, MITE reliance, microcode sequencer switches, and unknown branch behavior.

Frontend diagnosis flows from high-level under-delivery (`IDQ_UOPS_NOT_DELIVERED.*`) down to likely sources: instruction-cache stalls, DSB misses/switches, MITE delivery, branch-address clears, and microcode path delivery. Counter masks and inversion fields change events from raw occurrence counts into cycle conditions, so they are part of the event semantics.

## Dependencies

The definitions depend on Broadwell-DE frontend PMU encodings and perf's support for counter masks, edge detection, and inversion. Metrics in `bdwde-metrics.json` depend on these names for `tma_frontend_bound`, `tma_fetch_latency`, `tma_fetch_bandwidth`, `tma_dsb`, `tma_mite`, `tma_ms_switches`, `tma_icache_misses`, and related information metrics.

## Integration Points

These events surface through `perf list`, direct `perf stat`/`perf record` usage, and Broadwell-DE TMA metric groups. They integrate with pipeline and branch events because frontend stalls often interact with branch misprediction recovery, instruction-cache locality, and uop-cache coverage.

## Risks

Incorrect `CounterMask`, `EdgeDetect`, or `Invert` fields can change a cycle event into a count event or vice versa. Frontend events are easy to overinterpret because DSB/MITE/IDQ behavior is path-specific and affected by SMT, code alignment, microcode assists, and branch recovery. Renaming an event breaks derived metrics even if the raw encoding stays valid.

## Test and Build Signals

Build signals include JSON validity and successful perf PMU table generation. Runtime checks should verify `perf list` includes the frontend events and that `perf stat` can count representative fetch and IDQ events. Known workloads with tight loops, large instruction footprints, and branch-heavy code should produce distinguishable DSB, MITE, ICACHE, and under-delivery patterns, and `perf stat -M tma_frontend_bound` should resolve without unknown-event errors.
