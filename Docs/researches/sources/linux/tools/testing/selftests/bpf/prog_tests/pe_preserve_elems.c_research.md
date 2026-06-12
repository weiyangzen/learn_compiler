# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/pe_preserve_elems.c

## Purpose
Tests whether perf event array map elements are preserved when a program still holds the map after the userspace map fd is closed, depending on map sharing semantics.

## Important APIs/data structures
Uses `test_pe_preserve_elems.skel.h`, `perf_event_open`, `bpf_map_update_elem`, `bpf_prog_test_run_opts`, and BPF programs `read_array_1` and `read_array_2`.

## Control flow
`test_one_map()` opens a software perf event, stores its fd in the map, closes the perf fd, runs the BPF program and expects successful `bpf_perf_event_read_value`, then closes the map fd and runs the program again. For one map, the element should be gone and retval `-ENOENT`; for the shared perf-event map, read should still succeed. The top-level test runs both cases.

## Dependencies
Requires perf events, perf event array maps, generated skeleton, and BPF program test-run support.

## Integration points
Targets map element lifetime semantics for perf event fds and program-held map references.

## Risks
Closing `mfd` directly means the skeleton owns an fd that has been closed behind its abstraction; this is intentional but makes cleanup sensitive to fd ownership assumptions.

## Test/build signals
A pass requires initial perf reads to succeed, the non-preserving map to return `-ENOENT` after map fd close, and the preserving map to continue returning zero.
