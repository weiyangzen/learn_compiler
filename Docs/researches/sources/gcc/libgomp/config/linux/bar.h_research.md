# Research: sources/gcc/libgomp/config/linux/bar.h

## Purpose
This header defines the Linux private barrier type and inline state protocol used by the futex-based barrier implementation.

## Important APIs/Data Structures
`gomp_barrier_t` separates mostly-read `total/generation` from `awaited/awaited_final` using cacheline alignment. Important helpers include `gomp_barrier_init`, `gomp_barrier_wait_start`, `gomp_barrier_wait_final_start`, `gomp_team_barrier_done`, and `gomp_barrier_state_is_incremented`.

## Control Flow
The inline start helpers atomically decrement arrival counters and return a state value encoding both generation and flags such as `BAR_WAS_LAST`. Additional helpers manipulate task-pending, waiting-for-tasks, and cancelled flags while the out-of-line backend handles sleeping/waking.

## Dependencies
It depends on `mutex.h`, libgomp atomic memory-model macros, and the team/task lock discipline documented in the comments.

## Integration Points
`config/linux/bar.c` and generic barrier-facing code use this shared state machine. The cacheline layout is an integration detail aimed at reducing contention between readers and updaters.

## Risks
The inline/out-of-line split means the flag and memory-order protocol must remain perfectly synchronized. Small changes to layout or ordering can have large concurrency consequences.

## Test/Build Signals
Signals include correct generation advancement, no false sharing regressions in barrier-heavy workloads, and stable task/cancellation behavior.
