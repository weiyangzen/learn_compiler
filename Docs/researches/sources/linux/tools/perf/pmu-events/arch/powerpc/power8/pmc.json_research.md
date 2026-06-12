# Research: sources/linux/tools/perf/pmu-events/arch/powerpc/power8/pmc.json

## Purpose

This file defines POWER8 raw PMU events for performance monitor counter control/status behavior and threshold conditions. It is a compact table with 23 records covering PMC overflow events, PMC rewind/saved events, run PURR/SPURR accounting, suspended counting, and threshold-met or threshold-exceeded events.

The purpose is not to describe ordinary workload behavior directly, but to expose monitoring infrastructure events that help perf and users observe counter overflow, threshold filtering, and run-time accounting states.

## Important APIs/data structures

Each record follows the raw perf PMU event schema:

- `EventCode`: POWER8 hardware selector, such as `0x20010` for `PM_PMC1_OVERFLOW` or `0x401ea` for `PM_THRESH_EXC_128`.
- `EventName`: symbolic `PM_*` event name.
- `BriefDescription`: short description.
- `PublicDescription`: longer description when provided.

The event families are:

- PMC overflow: `PM_PMC1_OVERFLOW` through `PM_PMC6_OVERFLOW`.
- PMC rewind/saved state: `PM_PMC2_REWIND`, `PM_PMC2_SAVED`, `PM_PMC4_REWIND`, `PM_PMC4_SAVED`.
- run accounting: `PM_RUN_PURR`, `PM_RUN_SPURR`.
- disabled/suspended counting: `PM_SUSPENDED`.
- threshold events: `PM_THRESH_EXC_32`, `PM_THRESH_EXC_64`, `PM_THRESH_EXC_128`, `PM_THRESH_EXC_256`, `PM_THRESH_EXC_512`, `PM_THRESH_EXC_1024`, `PM_THRESH_EXC_2048`, `PM_THRESH_EXC_4096`, `PM_THRESH_MET`, and `PM_THRESH_NOT_MET`.

## Control flow

There is no executable control flow. perf consumes the records as selectable raw event metadata:

1. the POWER8 event table loader reads this JSON array.
2. perf maps each PMC or threshold `EventName` to its `EventCode`.
3. users or internal metric workflows can request these names.
4. the PMU records overflow, rewind, threshold, run accounting, or suspension behavior according to the selected event.

These events represent control and status transitions inside the monitoring subsystem rather than stages in the application pipeline.

## Dependencies

The file depends on perf's standard raw-event JSON parser and POWER8 PMU support for PMC overflow, rewind, threshold, PURR, SPURR, and suspended-state event selectors.

It has fewer visible dependencies from `metrics.json` than pipeline or broad workload events, but the run accounting events can be useful for elapsed/run-time normalization. The threshold events depend on correct PMU threshold configuration elsewhere in the profiling setup; by themselves, the event names only expose the countable condition.

## Integration points

This file integrates with perf event discovery and selection for low-level monitoring behavior. Typical integration points include:

- direct `perf stat -e PM_PMC*_OVERFLOW` style inspection of counter overflow conditions.
- threshold-based profiling workflows that need `PM_THRESH_*` events.
- run-accounting measurements through `PM_RUN_PURR` and `PM_RUN_SPURR`.
- debugging or validating PMU behavior when counters are suspended, rewound, or saved.

Because these events describe the PMU machinery, they are likely to be used by advanced profiling workflows and tooling validation more than by ordinary application-level performance summaries.

## Risks

The semantics are tightly coupled to POWER8 PMU configuration. Threshold events can be misleading if the profiler has not configured the threshold facility as expected. Overflow events are also counter-specific, so choosing the wrong PMC overflow event can produce valid counts that do not answer the intended question.

`PM_SUSPENDED` has event code `0x0`, which may require special handling or careful interpretation in tooling because zero can also look like an unset value in less robust parsers.

Descriptions are brief, and some `PublicDescription` fields are empty or inconsistent with `BriefDescription`. For example, threshold descriptions are mostly minimal, so users need architecture knowledge to interpret exact trigger behavior.

## Test/build signals

Useful validation signals include:

- JSON syntax validation succeeds and all 23 records include `EventCode`, `EventName`, `BriefDescription`, and `PublicDescription`.
- perf event generation preserves the `PM_PMC*`, `PM_RUN_*`, `PM_SUSPENDED`, and `PM_THRESH_*` names.
- duplicate-name checks pass within the full POWER8 event set.
- `perf list` exposes PMC overflow and threshold events on a POWER8-targeted build.
- targeted PMU tests or manual `perf stat` runs can select representative overflow, threshold, PURR/SPURR, and suspended events without parser or unsupported-event failures.
