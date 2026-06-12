# Research: sources/linux/tools/testing/selftests/bpf/prog_tests/iters.c

## Purpose
Aggregates iterator selftests for numeric iterators, test module sequence iterators, task/VMA traversal, task/thread traversal, and cgroup subsystem iterators.

## Important APIs/Data Structures
Uses many skeletons (`iters`, `iters_num`, `iters_task_vma`, `iters_task`, `iters_css_task`, `iters_css`, failure variants), cgroup helper APIs, pthreads, `/proc/self/maps`, `stack_mprotect()`, BSS result arrays, and `RUN_TESTS()`.

## Control Flow
The top-level test runs several verifier-style skeleton groups, conditionally runs test-module iterators, then executes subtests. Numeric and module sequence subtests attach briefly and compare BSS results to rodata expectations. Task VMA compares BPF-captured VMA ranges with `/proc/self/maps`. Task and cgroup tests create threads or cgroups, trigger syscalls, and assert traversal counts.

## Dependencies
Requires iterator kernel support, optional `bpf_testmod`, cgroup setup permissions, pthreads, process maps, and generated skeletons.

## Integration Points
Covers open-coded and explicit BPF iterators across numeric ranges, kernel module sequences, task lists, VMAs, and cgroup trees.

## Risks
Counts are sensitive to live process/thread state and cgroup setup cleanup. `/proc/self/maps` includes `[vsyscall]`, which the test skips explicitly. Optional testmod availability changes coverage.

## Test/Build Signals
Passing signals include successful `RUN_TESTS`, exact result-vs-expect comparisons, VMA range equality, task/thread counts, expected `EPERM` from `stack_mprotect`, and correct cgroup traversal metrics.
