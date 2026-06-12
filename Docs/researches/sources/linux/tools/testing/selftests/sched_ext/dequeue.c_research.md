# Research: sources/linux/tools/testing/selftests/sched_ext/dequeue.c

## Purpose
User-space driver for the sched_ext dequeue semantics scenarios implemented in BPF.

## Important APIs/Data Structures
Uses generated `dequeue` skeleton, scenario runner `run_scenario()`, a pthread affinity hammer, forked worker processes, BSS counter snapshots, and `struct scx_test` registration.

## Control Flow
Setup opens and loads the skeleton. Run executes scenarios for local/global direct dispatch from select/enqueue, shared DSQ, and BPF internal queue. Each scenario sets `test_scenario`, attaches the scheduler, forks workers, changes affinities to trigger scheduler-change dequeues, waits for workers, detaches, checks UEI and counter deltas, and prints aggregate dequeue counts. Cleanup destroys the skeleton.

## Dependencies
Depends on pthreads, fork/wait, CPU affinity APIs, libbpf, generated BPF skeleton, and `scx_test.h`.

## Integration Points
Registered as the `dequeue` test and tightly paired with `dequeue.bpf.c`.

## Risks
Scheduling and affinity races can affect exact counter values, so the test checks broad relationships. Worker process failures or affinity changes can obscure BPF-side failures.

## Test/Build Signals
Pass requires every scenario returning `SCX_TEST_PASS`, expected counter deltas, and UEI unregister rather than error.
