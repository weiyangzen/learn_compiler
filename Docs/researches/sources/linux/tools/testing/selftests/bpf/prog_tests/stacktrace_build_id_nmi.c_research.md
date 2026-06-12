# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/stacktrace_build_id_nmi.c

## Purpose
This file tests build-ID stack trace collection from an NMI/perf-event context. It verifies that a perf-event BPF program can collect stack traces and translate at least one entry to the build ID of `urandom_read`.

## Important APIs/data structures
It reuses the `test_stacktrace_build_id` skeleton but overrides the `oncpu` program type to `BPF_PROG_TYPE_PERF_EVENT`. Key APIs are `perf_event_open`, `bpf_program__attach_perf_event`, `read_perf_max_sample_freq`, `compare_map_keys`, `read_build_id`, and map iteration over `struct bpf_stack_build_id` entries.

## Control flow
The test opens the skeleton, sets program type, loads it, opens a CPU-cycles perf event on CPU 0, attaches the BPF program, runs random-data commands including `taskset 0x1 ./urandom_read 100000`, disables collection through `control_map`, compares stack map keys, scans for the `urandom_read` build ID, and retries once if translation races produce no match.

## Dependencies
Dependencies include hardware perf event support for `PERF_COUNT_HW_CPU_CYCLES`, the helper binary `urandom_read`, taskset availability, stack build-ID kernel support, and generated skeleton compatibility.

## Integration points
This is the NMI counterpart to `stacktrace_build_id.c`. It integrates perf event attachment with the same BPF maps but intentionally skips full IP comparison because NMI build-ID translation can fall back to IP entries.

## Risks
The test may skip on systems without CPU cycle perf events. It is sensitive to perf sampling rate, CPU affinity, NMI translation limitations, and the same build-ID race noted in the non-NMI test.

## Test/build signals
Passing signals are successful perf-event attachment, helper command success, bidirectional stack map key agreement, and at least one matching valid build-ID entry. Skip is expected when hardware cycles are unsupported.
