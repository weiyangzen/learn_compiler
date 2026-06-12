# Research: sources/linux/tools/testing/selftests/sched_ext/init_enable_count.c

## Purpose
Tests that sched_ext lifecycle callback counters behave correctly for pre-existing tasks, forked tasks, and tasks transitioning into sched_ext.

## Important APIs/Data Structures
Uses generated `init_enable_count` skeleton, forked child arrays, pipes for pre-fork synchronization, optional `SCX_OPS_SWITCH_PARTIAL`, `sched_setscheduler()` to `SCHED_EXT`, counter assertions, and `struct scx_test`.

## Control Flow
The helper runs once for global mode and once for partial-switch mode. It opens the skeleton, optionally sets partial flag, pre-forks many children blocked on a pipe, attaches scheduler and releases them to check init/exit coverage, reattaches, forks SCHED_EXT and normal children, waits for exits, and validates init/exit/enable/disable/fork/transition counters.

## Dependencies
Depends on fork/wait, pipes, scheduler class switching, libbpf, generated skeleton, and sched_ext user headers.

## Integration Points
Registered as `init_enable_count` in the runner and paired with the BPF counter scheduler.

## Risks
Large pre-fork count can stress small systems. Counter lower bounds account for unrelated tasks but can still be affected by timing and scheduler mode support.

## Test/Build Signals
Pass requires both global and partial scenarios meeting counter assertions.
