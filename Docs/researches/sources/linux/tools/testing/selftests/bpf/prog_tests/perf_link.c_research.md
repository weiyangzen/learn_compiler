# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/perf_link.c

## Purpose
This test verifies `BPF_LINK_TYPE_PERF_EVENT` link creation, introspection, and detach behavior for perf-event BPF programs.

## Important APIs/data structures
- `burn_cpu()` spins with `barrier()` to generate software CPU-clock samples.
- `test_perf_link()` creates a software perf event, loads `test_perf_link`, calls `bpf_link_create(..., BPF_PERF_EVENT, ...)`, reads `struct bpf_link_info`, and observes `skel->bss->run_cnt`.
- Uses `get_time_ns()` and `kern_sync_rcu()` from test helpers.

## Control flow
The test opens a `PERF_COUNT_SW_CPU_CLOCK` event, loads the skeleton, creates a BPF link for the perf-event program, and checks link info fields (`type`, `id`, `prog_id`). It spins until the BPF program increments `run_cnt` or a timeout expires. Then it closes the link, waits for RCU synchronization, burns CPU again, and asserts `run_cnt` no longer changes.

## Dependencies
Requires perf software events, `bpf_link_create`, `bpf_link_get_info_by_fd`, the generated `test_perf_link` skeleton, and helper timing/RCU synchronization functions.

## Integration points
The test exercises the kernel BPF link API directly rather than libbpf's high-level attach wrapper. The skeleton exposes a `handler` program and a `.bss` counter used as the run signal.

## Risks
Timing can be flaky on very slow or constrained systems if no perf sample arrives before `BURN_TIMEOUT_MS`. Missing RCU synchronization after close would make detach assertions race with in-flight perf callbacks.

## Test/build signals
Pass requires a valid perf fd, skeleton load, successful BPF link fd, link info with perf-event type and nonzero ids, at least one run before close, and no additional runs after link close.
