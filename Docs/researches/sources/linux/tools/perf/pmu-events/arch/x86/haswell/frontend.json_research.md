# Research: sources/linux/tools/perf/pmu-events/arch/x86/haswell/frontend.json

## Purpose

This file defines Haswell frontend PMU events for Linux perf. It is a JSON array of 29 descriptors covering branch-address clears, DSB-to-MITE switch penalties, instruction-cache activity, IDQ delivery paths, microcode sequencer involvement, and frontend uop delivery shortfall.

The purpose is to expose frontend supply and decode-path behavior through named perf aliases for analysis of instruction delivery bottlenecks.

## Important APIs/Data Structures

Each descriptor is a perf PMU event object. Important fields include:

- `EventName`: aliases under `BACLEARS`, `DSB2MITE_SWITCHES`, `ICACHE`, `IDQ`, and `IDQ_UOPS_NOT_DELIVERED`.
- `EventCode` and `UMask`: selector values for frontend events.
- `Counter`: always `0,1,2,3`.
- `CounterMask`: used heavily for cycle-threshold variants such as four-uop delivery cycles or zero/low-delivery cycles.
- `EdgeDetect`: used by occurrence-style events such as microcode sequencer switches.
- `Invert`: used by `IDQ_UOPS_NOT_DELIVERED.CYCLES_FE_WAS_OK`.
- `Errata`: present on 7 entries, mainly `IDQ_UOPS_NOT_DELIVERED` and `IDQ.EMPTY` variants.
- `SampleAfterValue`, `BriefDescription`, and selected `PublicDescription`: perf documentation and sampling metadata.

The largest family is `IDQ`, with 17 descriptors, followed by `IDQ_UOPS_NOT_DELIVERED` with 6 descriptors and `ICACHE` with 4 descriptors.

## Control Flow

The file is declarative event data. Perf resolves aliases to event selectors and modifiers, then programs Haswell core PMU counters. Many entries are variants of the same `EventCode` with different `UMask`, `CounterMask`, `EdgeDetect`, or `Invert` fields, so the measurement semantics are defined by the full object, not by event code alone.

The IDQ events separate delivery source paths: DSB, MITE, microcode sequencer, and combined variants. The uops-not-delivered family encodes thresholds for frontend starvation while the backend is not stalled.

## Dependencies

The descriptors depend on Haswell frontend PMU definitions and perf support for modifier fields including `CounterMask`, `EdgeDetect`, and `Invert`. Errata tags such as `HSD135` must remain visible to users and tooling.

The semantics also depend on Haswell frontend terminology: BPU, DSB, MITE, IDQ, RAT, and microcode sequencer.

## Integration Points

This file integrates with Haswell perf event tables and frontend bottleneck analysis workflows. It supplies events used by `perf stat` and `perf record` to distinguish instruction-cache misses, DSB/MITE delivery, microcode assists, branch resteers, and frontend under-delivery.

The events are often combined with cache, branch, and top-down metrics to determine whether bad instruction supply is due to I-cache, decode path, microcode, or branch-prediction recovery.

## Risks

Several important frontend events carry `HSD135` errata annotations, especially `IDQ_UOPS_NOT_DELIVERED` variants. The event-code reuse across many `IDQ` entries means consumers must preserve `UMask`, `CounterMask`, `EdgeDetect`, and `Invert`; dropping modifiers changes the meaning.

Two instruction-cache stall aliases, `ICACHE.IFDATA_STALL` and `ICACHE.IFETCH_STALL`, share the same event code and mask with nearly identical descriptions. Tooling that de-duplicates by selector may hide one alias.

## Test/Build Signals

The file is valid JSON and contains 29 descriptors. Build signals are successful pmu-events parsing and generated Haswell table compilation. Runtime signals include `perf list` showing frontend aliases and `perf stat` accepting representative `BACLEARS`, `ICACHE`, `IDQ`, and `IDQ_UOPS_NOT_DELIVERED` events on Haswell hardware.
