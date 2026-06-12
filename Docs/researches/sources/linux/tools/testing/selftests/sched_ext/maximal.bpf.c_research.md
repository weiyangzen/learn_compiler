# Research: sources/linux/tools/testing/selftests/sched_ext/maximal.bpf.c

## Purpose
Provides a maximal sched_ext BPF scheduler implementing most available callbacks to validate that the callback surface compiles, loads, attaches, and can run.

## Important APIs/Data Structures
Defines callbacks for select, enqueue, dequeue, dispatch, runnable/running/stopping/quiescent, yield, core-sched ordering, weight/cpumask/idle updates, CPU online/offline, init/exit task, enable/disable, cgroup lifecycle and moves, init, exit, plus a sched_switch tracepoint.

## Control Flow
The scheduler creates DSQ 0, enqueues tasks into it, dispatches by moving to local DSQ, and leaves most callbacks as no-op or simple success returns. It records or accepts cgroup and task lifecycle calls without complex policy.

## Dependencies
Depends on `scx/common.bpf.h`, cgroup structs, sched_ext cgroup support, tracepoint attachment, and DSQ creation/move helpers.

## Integration Points
Used by `maximal.c` as a direct load test and by `reload_loop.c` as the scheduler repeatedly attached/detached under stress.

## Risks
Because it intentionally spans many callbacks, verifier or ABI changes can break it before narrower tests. No-op callbacks validate plumbing, not policy correctness.

## Test/Build Signals
Build pass confirms broad BPF struct_ops API compatibility; runtime pass is successful attach/detach without errors.
