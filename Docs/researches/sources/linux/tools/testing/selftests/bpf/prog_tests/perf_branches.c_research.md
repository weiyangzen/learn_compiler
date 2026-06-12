# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/perf_branches.c

## Purpose
Tests `bpf_read_branch_records()` on a properly configured hardware perf event and on an improperly configured software perf event. It validates success shape and expected error returns.

## Important APIs/data structures
Uses `test_perf_branches.skel.h`, `perf_event_open`, `PERF_SAMPLE_BRANCH_STACK`, `struct perf_branch_entry`, `bpf_program__attach_perf_event`, and BSS fields `run_cnt`, `valid`, `required_size_out`, `written_stack_out`, and `written_global_out`.

## Control flow
The hardware subtest opens a CPU cycles perf event with branch stack sampling; unsupported environments skip. The no-hardware subtest opens a software CPU clock event without branch stack sampling. Both call a common helper that attaches the BPF program to the perf fd, pins the current thread to CPU 0, spins until the BPF program runs, detaches, and invokes a checker. The good checker validates positive sizes and alignment; the bad checker expects `-EINVAL` or `-ENOENT`.

## Dependencies
Requires perf events, pthread CPU affinity, generated skeleton, and optionally hardware branch stack support for the positive case.

## Integration points
Covers BPF perf-event programs reading branch record samples from perf infrastructure.

## Risks
Hardware branch stack support varies by architecture, virtualization, and CPU model; skip is expected for unsupported configurations. The spin loop is bounded but timing-sensitive.

## Test/build signals
A pass is either a skip for unsupported hardware branch stacks or valid aligned branch-record sizes for hardware, plus expected error codes for the software perf event case.
