# Research: sources/linux/include/linux/seqlock_types.h

## Purpose
This header defines the core seqlock and seqcount data types separately from the full API implementation. It allows structures to embed sequence counters or seqlocks with lighter type dependencies.

## Important APIs/Data Structures
`seqcount_t` contains an unsigned `sequence` and optionally a lockdep map. The `SEQCOUNT_LOCKNAME()` macro generates associated-lock sequence counter types for raw spinlocks, spinlocks, rwlocks, mutexes, and ww_mutexes. `struct seqlock` contains a `seqcount_spinlock_t seqcount` and a `spinlock_t lock`, and is typedefed as `seqlock_t`.

## Control Flow
There is no executable control flow. The types encode the state that `seqlock.h` manipulates during read/retry and write sections.

## Dependencies
The header depends on `linux/lockdep_types.h` when debug lock allocation is enabled and `linux/spinlock_types.h` for `spinlock_t`. Associated-lock pointer storage is included only with `CONFIG_DEBUG_LOCK_ALLOC`.

## Integration Points
It integrates data structure definitions across subsystems that need to embed seqlocks without importing the full inline API immediately.

## Risks
Direct access to `sequence` or associated lock fields would bypass memory-ordering, preemption, and lockdep rules enforced by the API. Correct users should treat the structures as implementation details and use `seqlock.h` helpers.

## Test/Build Signals
Build signals include structure layout compatibility under debug and non-debug configs. Runtime behavior is tested through the main seqlock API users and lockdep validation.
