# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/task_fd_query_tp.c

## Purpose
This file tests `bpf_task_fd_query()` for tracepoint programs attached through perf events. It verifies that querying a perf event FD reports `BPF_FD_TYPE_TRACEPOINT` and the expected tracepoint name.

## Important APIs/data structures
The core helper `test_task_fd_query_tp_core()` uses `bpf_prog_test_load` for `./test_tracepoint.bpf.o`, reads tracepoint IDs from tracingfs/debugfs, opens a perf event with `perf_event_open`, attaches BPF using `PERF_EVENT_IOC_SET_BPF`, and calls `bpf_task_fd_query`.

## Control flow
The top-level test runs the helper for `sched/sched_switch` and `syscalls/sys_enter_read`. The helper resolves the tracepoint ID, opens and enables the perf event, attaches the BPF program, queries the current task's perf FD, and validates fd type and returned tracepoint name.

## Dependencies
Dependencies include tracingfs or debugfs access, perf tracepoint support, the compiled `test_tracepoint.bpf.o` object, and `bpf_task_fd_query` kernel support.

## Integration points
The file integrates traditional perf-event tracepoint attachment with BPF task FD metadata query APIs.

## Risks
The code path depends on tracefs/debugfs mount location and tracepoint ID file availability. The perf-event error check appears to use `err` rather than `pmu_fd` after `perf_event_open`, so failures may be reported indirectly by later operations.

## Test/build signals
Passing signals are successful tracepoint ID reads, perf event open/enable, BPF attach by ioctl, and `bpf_task_fd_query()` returning the expected type/name for both tracepoints.
