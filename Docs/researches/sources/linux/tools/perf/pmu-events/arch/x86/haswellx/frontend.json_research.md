# Research: sources/linux/tools/perf/pmu-events/arch/x86/haswellx/frontend.json

## Purpose

`frontend.json` defines Haswell Xeon PMU events for instruction fetch, decode, micro-op delivery, and frontend stalls. It covers branch resteers, DSB-to-MITE switches, instruction-cache hits and misses, IDQ delivery from DSB/MITE/microcode sequencer paths, and cycles where the frontend underdelivers uops.

## Important APIs/Data Structures

The file is a JSON array of event descriptors. Core fields are `EventName`, `EventCode`, `UMask`, `Counter`, `SampleAfterValue`, `BriefDescription`, and `PublicDescription`; optional modifier fields include `CounterMask`, `EdgeDetect`, `Invert`, and `Errata`. Important families include `BACLEARS.ANY`, `DSB2MITE_SWITCHES.PENALTY_CYCLES`, `ICACHE.*`, `IDQ.*`, and `IDQ_UOPS_NOT_DELIVERED.*`.

## Control Flow

Perf converts the descriptors into generated Haswell Xeon event lookup tables. At runtime, selected frontend events program the core PMU with the listed event code, mask, and modifiers. Cycle-threshold events use counter masks, edge detection, or inversion to distinguish raw uop counts from cycles with a particular delivery condition.

## Dependencies

The file depends on Haswell Xeon frontend PMU encodings, perf's support for event selector modifiers, and consistent naming across metrics that reference frontend bottleneck events. Instruction-cache and IDQ events feed higher-level frontend bandwidth and latency analysis.

## Integration Points

These events integrate with perf's Haswell Xeon event catalog and provide raw inputs for frontend-bound metrics. They help distinguish instruction-cache misses, DSB coverage, MITE decode delivery, microcode sequencer delivery, and cycles where the backend could accept more uops than the frontend delivered.

## Risks

Frontend events are modifier-heavy, especially `IDQ_UOPS_NOT_DELIVERED.*` entries that rely on counter masks and inversion semantics. Similar event names can count uops, cycles, or occurrences, so descriptions and masks must remain aligned. Instruction-cache aliases or duplicate-looking stall events must be preserved only when they reflect distinct intended names.

## Test/Build Signals

Signals include successful JSON parsing, generated event tables, and `perf list` showing `BACLEARS`, `ICACHE`, `IDQ`, and `IDQ_UOPS_NOT_DELIVERED` events. Runtime validation should use branch-heavy, instruction-cache-sensitive, and decode-stress workloads to confirm the events schedule and change in expected directions.
