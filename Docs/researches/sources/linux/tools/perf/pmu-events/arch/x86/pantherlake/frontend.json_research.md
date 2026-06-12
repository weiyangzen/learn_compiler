# Research: sources/linux/tools/perf/pmu-events/arch/x86/pantherlake/frontend.json

## Purpose

This file defines Panther Lake frontend PMU events for branch resteers, decode stalls, instruction cache behavior, frontend-retired attribution, IDQ delivery, DSB/MITE/MS flow, and topdown frontend bubbles. It contains 56 descriptors for `cpu_core` and `cpu_atom`.

## Important APIs and Data Structures

The file is a JSON array of perf event descriptors using standard fields such as `EventName`, `EventCode`, `UMask`, `Unit`, `Counter`, `SampleAfterValue`, and descriptions. Special fields include `MSRIndex`/`MSRValue` for many `FRONTEND_RETIRED` core events, `CounterMask` for cycle-qualified delivery events, `EdgeDetect` for period or switch events, and `Invert` for `IDQ_BUBBLES.CYCLES_FE_WAS_OK`.

Major families are `BACLEARS`, `DECODE`, `DSB2MITE_SWITCHES`, `FRONTEND_RETIRED`, `FRONTEND_RETIRED_SOURCE`, `ICACHE`, `ICACHE_DATA`, `ICACHE_TAG`, `IDQ`, `IDQ_BUBBLES`, and `MS_DECODED`.

## Control Flow

There is no executable control flow. Perf tooling parses descriptors and maps event names to raw selector fields. At runtime, perf chooses the descriptor for the active PMU unit and programs any required MSR filters, edge detection, inversion, or counter masks.

## Dependencies

The descriptors depend on Panther Lake frontend PMU hardware semantics for the branch prediction unit, DSB, MITE, microcode sequencer, instruction cache, and IDQ. The `FRONTEND_RETIRED` core events depend on MSR `0x3F7` filter values. `cpu_atom` frontend events use different event codes for BACLEARS, ICACHE, frontend-retired source, and micro-sequencer decoded events.

## Integration Points

This file feeds perf frontend analysis. It supports `perf stat` and `perf record` workflows that diagnose frontend bound behavior, instruction-cache misses, decode path pressure, unknown branch resteers, microcode sequencing, and frontend starvation latency thresholds. `IDQ_BUBBLES.CORE` is explicitly positioned as a numerator for the Frontend Bound topdown category.

## Risks

The file has duplicate event names across units, especially `BACLEARS.ANY` and `FRONTEND_RETIRED.ITLB_MISS`. MSR-filtered events must preserve their exact `MSRValue`; otherwise several distinct latency thresholds and retired-source events collapse into the same raw selector. `CounterMask`, `EdgeDetect`, and `Invert` materially change event meaning, so dropping those fields would turn cycle/period metrics into different counts. Some event descriptions are terse, so downstream documentation should not infer more semantics than the raw descriptor states.

## Test and Build Signals

The file should pass JSON parsing and perf pmu-events generation. `perf list` should expose frontend Panther Lake events under both `cpu_core` and `cpu_atom` where applicable. Runtime checks should include an MSR-filtered `FRONTEND_RETIRED.*` event, an edge-detected event such as `IDQ.MS_SWITCHES` or `ICACHE_DATA.STALL_PERIODS`, and an inverted counter-mask event such as `IDQ_BUBBLES.CYCLES_FE_WAS_OK`.
