# Research: sources/gcc/libgomp/config/gcn/bar.h

## Purpose
This header defines the AMD GCN private barrier type and the inline state transitions shared by the GCN barrier implementation.

## Important APIs/Data Structures
`gomp_barrier_t` stores `total`, `generation`, `awaited`, and `awaited_final`; `gomp_barrier_state_t` is an unsigned flag/counter word. Important inline helpers include `gomp_barrier_wait_start`, `gomp_barrier_wait_final_start`, `gomp_team_barrier_set_task_pending`, `gomp_team_barrier_done`, and `gomp_barrier_state_is_incremented`.

## Control Flow
The inline start helpers snapshot generation, decrement awaited counters, and mark the caller as the last participant when the count reaches zero. Later helpers mutate low-bit flags for task pending, waiting-for-tasks, and cancellation while the out-of-line implementation handles the actual wait mechanics.

## Dependencies
It depends on `mutex.h`, libgomp memory-model macros, and the surrounding team/task logic that holds `team->task_lock` when mutating certain flags.

## Integration Points
`bar.c`, generic barrier entry points, and team/task code all share this contract. The low-bit flag layout is especially important because both waiters and wakers interpret the same `generation` field.

## Risks
Any mismatch between the inline flag protocol and the out-of-line wait loops causes deadlocks or missed wakeups. Generation overflow is handled explicitly, so that logic is another sensitive correctness point.

## Test/Build Signals
Signals include successful compilation of all GCN barrier users and correct progression of barrier generations, including final barriers and cancellation paths.
