# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/test_task_work.c

## Purpose
This test validates BPF task work usage from perf-event programs across hash, array, and LRU maps, plus generated failure cases.

## Important APIs/data structures
`struct elem` contains a string payload and `struct bpf_task_work`. `perf_event_open()` creates a CPU-cycle perf event for a child process. `verify_map()` scans a BPF map and validates that any processed entries contain the expected string.

## Control flow
`test_task_work()` runs `task_work_run()` for three program/map combinations and then `RUN_TESTS(task_work_fail)`. `task_work_run()` creates a pipe and child, opens the skeleton with all programs disabled, enables one named program, stores a userspace string pointer in BSS, loads, attaches to the child's perf event, releases the child through the pipe, waits for samples, finds the named map, and verifies written data. Cleanup handles link/fd/skeleton destruction and unblocks the child on failure.

## Dependencies
Dependencies include `task_work.skel.h`, `task_work_fail.skel.h`, perf hardware cycle events, fork/pipe/wait, and BPF task-work kernel support.

## Integration points
The file integrates perf-event attachment, userspace pointer passing, task-work scheduling, and map verification.

## Risks
Perf hardware events may be unavailable, in which case the subtest skips. A child stuck behind the pipe would hang without the cleanup unblock path.

## Test/build signals
Pass requires perf attach success or a supported skip, child completion, map entries containing `"hello world"`, and generated failure-suite results.
