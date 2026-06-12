# Research: sources/linux/tools/perf/pmu-events/arch/x86/ivybridge/other.json

## Purpose
This JSON file defines four Ivy Bridge core PMU events that do not fit the larger cache, memory, frontend, or floating-point categories. They cover privilege-level cycle accounting and split/uncacheable lock duration.

## Important APIs/data structures
The file is a JSON array of event objects. Important fields are `EventName`, `EventCode`, `UMask`, `Counter`, `CounterMask`, `EdgeDetect`, `SampleAfterValue`, `BriefDescription`, and `PublicDescription`. The events are `CPL_CYCLES.RING0`, `CPL_CYCLES.RING0_TRANS`, `CPL_CYCLES.RING123`, and `LOCK_CYCLES.SPLIT_LOCK_UC_LOCK_DURATION`.

## Control flow
There is no executable control flow. Perf parses the four objects and makes them selectable by event name. `CPL_CYCLES.RING0_TRANS` uses edge detection to count transitions rather than residency cycles, while the other CPL events count cycles in privilege-level ranges.

## Dependencies
The definitions depend on Ivy Bridge core PMU encodings for current privilege level and lock-cycle events. They also depend on perf preserving modifiers such as `CounterMask` and `EdgeDetect` because those modifiers distinguish cycle residency from transition counting.

## Integration points
These events integrate with perf's Ivy Bridge event list and with analyses that need OS/user privilege split or split-lock diagnostics. They can complement metrics in `ivb-metrics.json` that estimate kernel utilization or lock latency, though this file itself defines only raw events.

## Risks
The `CPL_CYCLES` names are close but semantically different: `RING0` and `RING123` are cycle categories, while `RING0_TRANS` is transition-oriented. Dropping `EdgeDetect` would corrupt transition counts. Split-lock duration can be workload- and platform-sensitive, so it should be interpreted with context rather than as a universal bottleneck signal.

## Test/build signals
Signals include valid JSON and successful event-table generation. Runtime smoke tests can list and schedule `CPL_CYCLES.RING0`, `CPL_CYCLES.RING123`, and `LOCK_CYCLES.SPLIT_LOCK_UC_LOCK_DURATION` on Ivy Bridge hardware, then verify `RING0_TRANS` behaves as an edge-detected transition event.
