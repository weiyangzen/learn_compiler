# Research: sources/linux/tools/perf/tests/evsel-tp-sched.c

## Purpose
This test verifies that sched tracepoint evsels expose expected field sizes and signedness through libtraceevent metadata.

## Important APIs and Data Structures
`evsel__test_field` obtains a `tep_format_field` with `evsel__field` and checks `field->size` plus `TEP_FIELD_IS_SIGNED`. The tested evsels are `sched:sched_switch` and `sched:sched_wakeup`.

## Control flow
The test creates a sched_switch evsel, validates `prev_*` and `next_*` fields, deletes it, creates a sched_wakeup evsel, validates `comm`, `pid`, `prio`, and `target_cpu`, then returns aggregate status.

## Dependencies
It depends on libtraceevent, sched tracepoint metadata availability, tracefs permissions, and evsel tracepoint creation.

## Integration points
`suite__perf_evsel__tp_sched_test` registers one test case with a permissions skip reason. It is conditionally included under `HAVE_LIBTRACEEVENT`.

## Risks
Tracepoint format changes or architecture-specific type sizes can affect field expectations, especially `prev_state` as `sizeof(long)`. Permission failures skip only the first evsel creation path.

## Test and Build Signals
Runtime signal is `perf test "Parse sched tracepoints fields"` returning `Ok` or `Skip (permissions)`.
