# Research: sources/linux/tools/perf/arch/x86/tests/topdown.c

## Purpose

`topdown.c` implements the perf self-test named "x86 topdown". It validates that PMU events advertised through perf's event metadata are classified consistently by the x86 topdown helper functions.

The test is primarily about distinguishing topdown slots events, topdown metric events, and ordinary events on PMUs that support perf metrics.

## Important APIs and Data Structures

The core callback is `event_cb(void *state, struct pmu_event_info *info)`. It builds an event string of the form `pmu/name/`, parses it into a temporary `evlist`, and checks each resulting `evsel`.

The test entry point is `test__x86_topdown()`, registered through `DEFINE_SUITE("x86 topdown", x86_topdown)`.

Important helper APIs used here include `topdown_sys_has_perf_metrics()`, `perf_pmus__scan_core()`, `perf_pmu__for_each_event()`, `parse_events()`, `arch_is_topdown_slots()`, and `arch_is_topdown_metrics()`.

## Control Flow

If the system does not expose perf metrics support, `test__x86_topdown()` returns success without scanning. Otherwise it scans core PMUs and calls `event_cb()` for each PMU event.

The callback parses one event at a time, then classifies the resulting `evsel` name. Known non-topdown events with confusing names, such as `uops_retired.slots` and several `topdown.*_slots` names, must not be classified as topdown slots or metrics. Names containing `slots` should classify as slots only on the core raw PMU. Names containing `topdown` should classify as metrics only on the core raw PMU. All other events must classify as neither.

## Dependencies

The file depends on perf's PMU scan/event metadata APIs, event parser, `evlist`/`evsel` iteration helpers, debug output, errno values, and x86 topdown utility functions.

The checks depend on PMU event names and PMU type assignments. `PERF_TYPE_RAW` is treated as the p-core/core PMU type for the classification rules in this test.

## Integration Points

This test integrates with the x86 utility logic in `arch/x86/util/topdown.h` and related event-selection code. It is a guard against metadata or parser changes that would cause perf to insert, group, or label topdown events incorrectly.

It also connects PMU event JSON/table data to runtime parsed `evsel` objects, because the callback validates parsed events rather than raw metadata names alone.

## Risks

The test's name-based rules are intentionally heuristic and can become stale if PMU event naming conventions change. False positives are possible for new events containing `slots` or `topdown` but not fitting the current topdown contract.

Parser failures set the shared return state to `TEST_FAIL`, but the callback still cleans up the temporary `evlist`. Missing PMU metadata or systems without perf metrics reduce coverage by returning success early.

## Test/Build Signals

Build success confirms parser, PMU, evlist, and topdown helper APIs are available. Runtime success on a perf-metrics system means every scanned core PMU event parses and receives the expected topdown slot/metric classification. Verbose failures print the parsed event name with "Broken topdown information".
