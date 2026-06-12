# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/free_timer.c

## Purpose
Stress-tests BPF timer lifetime behavior when one thread starts timers while another overwrites them, targeting races around freeing timer-backed map values.

## Important APIs/Data Structures
Uses `free_timer.skel.h`, `struct run_ctx`, two `struct bpf_program *` handles (`start_timer`, `overwrite_timer`), `pthread_barrier_t`, atomic start/stop flags, CPU affinity, and `bpf_prog_test_run_opts()`.

## Control Flow
The test loads the skeleton, locates both programs by name, starts two pinned threads, releases them, and repeats a barrier-coordinated sequence where the start thread starts timers and the overwrite thread overwrites them. Thread return bitmasks report test-run or BPF retval failures.

## Dependencies
Requires pthreads, at least CPUs 0 and 1 for the intended affinity, BPF timer support, and generated `free_timer` skeleton. Load may return `EOPNOTSUPP`, in which case the test skips.

## Integration Points
Combines userspace concurrency with BPF program test-run to exercise kernel timer cleanup and map-value replacement paths.

## Risks
Thread creation failure or limited CPU affinity can reduce stress. The barrier sequence assumes both threads reach each phase; early setup failures must set stop flags to avoid hangs.

## Test/Build Signals
Passing signals are successful skeleton load, both programs found, both threads joined, and zero combined pthread/test-run/BPF-return error bits.
