# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/tp_attach_query.c

## Purpose
This file tests querying BPF programs attached to perf tracepoint events through `PERF_EVENT_IOC_QUERY_BPF`.

## Important APIs/data structures
The entry point is `serial_test_tp_attach_query()`. It uses `struct perf_event_attr`, `struct perf_event_query_bpf`, `struct bpf_prog_info`, `bpf_prog_test_load()`, `bpf_prog_get_info_by_fd()`, `perf_event_open`, and perf ioctls `PERF_EVENT_IOC_ENABLE`, `PERF_EVENT_IOC_SET_BPF`, `PERF_EVENT_IOC_QUERY_BPF`, and `PERF_EVENT_IOC_DISABLE`.

## Control flow
The test locates the `sched:sched_switch` tracepoint ID under tracing or debugfs, configures a tracepoint perf event, allocates a query buffer, and iterates three times. Each iteration loads the same tracepoint BPF object, records its program ID, opens/enables a perf event on CPU 0, performs targeted negative/edge query checks, attaches the program, queries the attached program list, and verifies returned IDs match the load order. Cleanup unwinds perf FDs and BPF objects in reverse.

## Dependencies
Dependencies include mounted tracefs/debugfs, perf tracepoint support, `./test_tracepoint.bpf.o`, libbpf loading, and sufficient permission for perf tracepoint events.

## Integration points
The file integrates the BPF selftest runner with the perf event BPF attachment API. It validates both attach (`PERF_EVENT_IOC_SET_BPF`) and query semantics for consumers that need to enumerate programs attached to a perf event.

## Risks
The cleanup labels are intentionally stacked inside the loop; changes can easily break reverse cleanup. Permissions or unavailable tracing paths can cause early failure. The test assumes query order matches attachment order for the three programs.

## Test/build signals
Success requires loading three tracepoint programs, opening/enabling perf events, query count results of 0, 2, and `i + 1` in the checked cases, expected `EFAULT` and `ENOSPC` negatives, and exact program ID matches.
