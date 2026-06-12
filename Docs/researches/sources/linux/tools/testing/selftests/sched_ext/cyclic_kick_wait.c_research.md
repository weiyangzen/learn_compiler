# Research: sources/linux/tools/testing/selftests/sched_ext/cyclic_kick_wait.c

## Purpose
User-space sched_ext test for `SCX_KICK_WAIT` forward progress under a deliberate three-CPU wait cycle.

## Important APIs/Data Structures
Defines `struct worker_ctx`, worker pthreads, `join_worker()` using timed joins, generated `cyclic_kick_wait` skeleton, and `struct scx_test` callbacks.

## Control Flow
Setup opens the skeleton. Run finds three CPUs from the process affinity mask, writes them into BPF rodata, loads and attaches the scheduler, starts workers pinned across those CPUs, lets them run, requests exit, joins them, verifies UEI did not report scheduler failure, and destroys the link. Cleanup destroys the skeleton.

## Dependencies
Depends on pthreads, CPU affinity APIs, libbpf, the generated BPF skeleton, and `scx_test.h`.

## Integration Points
Registered in the sched_ext runner as `cyclic_kick_wait` and paired with its BPF scheduler.

## Risks
Skips on systems with fewer than three available CPUs. Timed joins are important because a kernel deadlock may otherwise hang the runner.

## Test/Build Signals
Pass is all workers joined and UEI kind `SCX_EXIT_NONE`; skip is insufficient CPU affinity.
