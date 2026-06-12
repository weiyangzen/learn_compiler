# Research: sources/linux/tools/perf/pmu-events/arch/x86/ivytown/frontend.json

## Purpose

This file defines Ivytown frontend PMU events. Its 30 descriptors cover branch address clears, DSB-to-MITE switches, DSB fill limits, instruction-cache hits/misses/stalls, IDQ delivery sources, microcode-sequencer delivery, and frontend under-delivery cycles.

## Important APIs/Data Structures

The file is a JSON array of event descriptors with fields such as `EventName`, `EventCode`, `UMask`, `Counter`, `BriefDescription`, `PublicDescription`, `SampleAfterValue`, `CounterMask`, `Invert`, and `EdgeDetect`. Major families include `BACLEARS.*`, `DSB2MITE_SWITCHES.*`, `DSB_FILL.*`, `ICACHE.*`, `IDQ.*`, and `IDQ_UOPS_NOT_DELIVERED.*`.

## Control Flow

Perf consumes the file during alias generation. At runtime, the selected alias programs the core PMU. Some descriptors count uops or events, while counter-mask and invert combinations count cycles with specific IDQ delivery conditions, such as zero to three uops delivered or cycles where the frontend was not the limiting factor.

## Dependencies

The file depends on Ivytown frontend PMU encodings and perf support for counter masks, inverted masks, and edge-detected events. The metrics file depends on these names for frontend-bound, fetch-bandwidth, fetch-latency, DSB, MITE, and microcode-sequencer calculations.

## Integration Points

These aliases integrate with top-down frontend analysis, instruction-cache studies, branch resteer diagnosis, decoded-stream-buffer analysis, and microcode delivery investigations. They pair with pipeline, branch, and retirement events to explain why slots were not delivered to the backend.

## Risks

IDQ events use subtle distinctions between uops delivered, cycles with any delivery, cycles with four uops, and cycles with limited delivery. `CounterMask`, `Invert`, and `EdgeDetect` fields can change an event from occurrence counting to thresholded cycle counting. DSB/MITE source attribution can be misread if microcode-sequencer uops are not separated.

## Test/Build Signals

Signals include JSON validation, generated aliases, `perf list` visibility for `IDQ*`, `ICACHE*`, and `DSB*` names, and runtime movement under I-cache-miss workloads, large basic-block loops, DSB-friendly loops, branch-resteer tests, and microcoded-instruction workloads.
