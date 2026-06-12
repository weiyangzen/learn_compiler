# Research: sources/linux/tools/perf/tests/openat-syscall-all-cpus.c

## Purpose
This file tests counting the `syscalls:sys_enter_openat` tracepoint on every online CPU. It verifies that per-CPU counts match the number of `openat()` calls generated while the process is pinned to each CPU.

## Important APIs/data structures
Key structures are `struct evsel`, `struct perf_cpu_map`, `struct perf_thread_map`, `cpu_set_t`, and perf counts storage. Important APIs include `perf_cpu_map__new_online_cpus()`, `thread_map__new_by_tid()`, `evsel__newtp()`, `evsel__open()`, `sched_setaffinity()`, `evsel__read_on_cpu()`, and `perf_counts()`.

## Control flow
The test creates a thread map for the current process and an online CPU map, opens the openat tracepoint over all CPUs, then iterates CPUs. For each CPU below `CPU_SETSIZE`, it pins the process, performs `111 + idx` openat calls, and clears the affinity bit. It then reads the evsel count for each CPU index and compares it with the expected per-CPU call count.

## Dependencies
It depends on syscall tracepoints, tracefs availability, perf event permissions, CPU affinity support, `/etc/passwd` being openable, and online CPU discovery.

## Integration points
This validates perf stat-style tracepoint counting over CPU maps with a thread target, including correct count indexing by CPU.

## Risks
CPUs with IDs beyond `CPU_SETSIZE` are skipped for affinity generation and validation. Permission failures and missing tracepoints return skips. The process affinity is changed during the test and is not explicitly restored to its original mask.

## Test/build signals
Registered as `suite__openat_syscall_event_on_all_cpus` with a permissions skip reason. Failures report affinity errors, read errors, or per-CPU expected/got count mismatches.
