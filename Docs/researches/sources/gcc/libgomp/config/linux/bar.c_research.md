# Research: sources/gcc/libgomp/config/linux/bar.c

## Purpose
This file implements Linux-specific barriers for libgomp using atomic state and the futex syscall.

## Important APIs/Data Structures
The major APIs are `gomp_barrier_wait`, `gomp_barrier_wait_last`, `gomp_team_barrier_wait`, `gomp_team_barrier_wait_final`, `gomp_team_barrier_wait_cancel`, `gomp_team_barrier_cancel`, and the wait-end/wake helpers. They operate on `gomp_barrier_t` and `gomp_barrier_state_t` from `bar.h`.

## Control Flow
The last thread to arrive resets the awaited counter, advances `generation`, and wakes sleepers with `futex_wake`; non-last threads sleep via `do_wait` until `generation` changes. Team barriers add task-pending and cancellation handling, rechecking generation bits after each wake and delegating task execution to `gomp_barrier_handle_tasks` when required.

## Dependencies
It depends on `wait.h` for futex wait primitives, on team/task state from `libgomp.h`, and on the flag protocol defined in `bar.h`.

## Integration Points
Public API entry points in `barrier.c` dispatch here on Linux hosts. Team scheduling, tasking, and cancellation all rely on this backend's generation/flag protocol.

## Risks
Correctness depends on subtle memory ordering and futex wakeup behavior. Lost wakeups or incorrect flag handling would deadlock whole teams.

## Test/Build Signals
Signals include correct barrier release, fast "last thread" optimization for `gomp_barrier_wait_last`, proper task-pending wakeups, and responsive cancellation.
