# Research: sources/linux/include/linux/lockdep.h

## Purpose
Declares runtime locking correctness validation interfaces and macros. It records lock classes, dependency chains, acquisition/release events, IRQ context expectations, and lock statistics hooks when configured.

## Important APIs/Data Structures
Key structures in this header include `struct lock_list` and `struct lock_chain`. Major APIs/macros include `lockdep_init`, `lockdep_reset`, `lockdep_init_map*`, `lockdep_set_class*`, `lock_acquire`, `lock_release`, `lock_sync`, `lock_is_held_type`, assertion macros, pin/unpin helpers, `LOCK_CONTENDED`, lock-family acquire/release wrappers, `might_lock*`, and IRQ/preemption context assertions.

## Control Flow
With `CONFIG_LOCKDEP`, lock initialization assigns class keys and acquisition/release calls update dependency state. Assertions query held-lock state and warn when expectations fail. Without lockdep, most operations compile to no-ops while preserving type use and dead-code elimination.

## Dependencies
Includes `lockdep_types.h`, SMP/percpu headers, and under `CONFIG_LOCKDEP` linkage, list, debug locks, and stacktrace headers.

## Integration Points
All major lock types route their debug hooks through this header: spinlocks, rwlocks, mutexes, rwsems, seqcounts, local locks, wait overrides, RCU suspicious checks, and lock statistics.

## Risks
Incorrect class keys can hide real inversions or create false positives. `lockdep_off/on` manipulate per-task recursion state and must be balanced. Some APIs intentionally do not exist in non-lockdep builds because their results are undefined.

## Test/Build Signals
`CONFIG_LOCKDEP`, `CONFIG_PROVE_LOCKING`, `CONFIG_LOCK_STAT`, and raw-lock nesting configs exercise different branches. Runtime signals are lockdep splats, IRQ/preemption assertion warnings, lock chain diagnostics, and lockstat counters.
