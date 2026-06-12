# Research: sources/linux/tools/perf/tests/event_groups.c

## Purpose
This test checks valid and invalid perf event group combinations involving hardware, software, and uncore PMU events.

## Important APIs and Data Structures
`types` and `configs` store one hardware, one software, and one discovered uncore event. `uncore_pmus` lists known uncore PMUs and configs. `event_open` wraps `sys_perf_event_open` for group leaders and siblings.

## Control flow
`setup_uncore_event` scans PMUs, selects a supported uncore event, and verifies it opens. `test__event_groups` tries every 3-event combination. `run_test` opens a leader and two siblings, treating combinations containing both hardware and uncore positions as expected failures through the `erroneous` predicate.

## Dependencies
It depends on PMU scanning, perf_event_open permissions, hardware/software PMUs, and at least one supported uncore PMU from the table.

## Integration points
Registered as `DEFINE_SUITE("Event groups", event_groups)`.

## Risks
The expected-error logic is compact and tied to the current `types` indexes. PMU availability and permissions often cause skip. Platform-specific event constraints require the all-hardware special case using instructions for the second sibling.

## Test and Build Signals
Runtime signal is `perf test "Event groups"` returning `Ok` after logging pass/fail for combinations, or `Skip` without usable uncore PMU.
