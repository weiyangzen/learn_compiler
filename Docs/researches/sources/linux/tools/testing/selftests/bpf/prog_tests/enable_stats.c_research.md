# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/enable_stats.c

## Purpose
Verifies enabling BPF runtime statistics populates program run time and run count.

## Important APIs/data structures
Uses `test_enable_stats` skeleton, `bpf_enable_stats(BPF_STATS_RUN_TIME)`, `bpf_prog_get_info_by_fd`, and `struct bpf_prog_info`.

## Control flow
The test loads the skeleton, enables runtime stats and keeps the returned FD open, attaches then detaches the program, queries program info, and checks `run_time_ns` is nonzero and `run_cnt` matches the BPF-side count.

## Dependencies
Requires runtime stats support in the kernel and generated skeleton.

## Integration points
Connects global BPF stats enablement with per-program info reporting.

## Risks
Stats only remain enabled while `stats_fd` is open; premature close would invalidate the test.

## Test/build signals
Success is nonzero runtime and `run_cnt == skel->bss->count`.
