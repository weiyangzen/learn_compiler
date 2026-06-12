# Research: sources/linux/tools/perf/pmu-events/arch/x86/ivybridge/frontend.json

## Purpose
This JSON file defines 30 Ivy Bridge core PMU events for instruction frontend behavior. It covers branch resteers, DSB-to-MITE switches, DSB fill limits, instruction-cache hits and misses, IDQ delivery sources, microcode sequencer delivery, and uops-not-delivered top-down signals.

## Important APIs/data structures
The file is a JSON array of event objects. Important fields include `EventName`, `EventCode`, `UMask`, `Counter`, `CounterMask`, `EdgeDetect`, `Invert`, `SampleAfterValue`, `BriefDescription`, and `PublicDescription`. Major families are `BACLEARS`, `DSB2MITE_SWITCHES`, `DSB_FILL`, `ICACHE`, `IDQ`, and `IDQ_UOPS_NOT_DELIVERED`.

## Control flow
There is no executable control flow. Perf's generator parses the events and preserves modifiers such as edge detection, inversion, and counter masks. At runtime, those modifiers affect whether perf counts cycles, occurrences, thresholded conditions, or inverted delivery conditions for the selected frontend event.

## Dependencies
The definitions depend on Ivy Bridge core PMU frontend encodings and perf's support for event modifiers represented in JSON. Top-down frontend metrics in `ivb-metrics.json` depend on these event names, especially `IDQ_UOPS_NOT_DELIVERED.CORE`, `IDQ.ALL_DSB_CYCLES_*`, `IDQ.ALL_MITE_CYCLES_*`, and `DSB2MITE_SWITCHES.PENALTY_CYCLES`.

## Integration points
The file integrates with `perf list`, `perf stat`, and Ivy Bridge top-down metrics for frontend-bound diagnosis. It provides the raw events needed to separate fetch bandwidth, fetch latency, instruction-cache misses, DSB utilization, MITE utilization, and microcode sequencer behavior.

## Risks
Frontend events often use counter masks and inverted conditions, so dropping fields such as `CounterMask`, `Invert`, or `EdgeDetect` changes the meaning. Some IDQ events count cycles, others count uops; mixing them without unit awareness can distort derived metrics. Frontend top-down metrics are sensitive to event availability and group scheduling.

## Test/build signals
Build signals are valid JSON and successful generation. Runtime validation can check `perf list` for the frontend event names and run smoke stats for `ICACHE.MISSES`, `IDQ_UOPS_NOT_DELIVERED.CORE`, `IDQ.MITE_UOPS`, and `DSB2MITE_SWITCHES.PENALTY_CYCLES` on Ivy Bridge hardware.
