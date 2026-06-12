# Research: sources/llvm-project/libcxx/include/__atomic/atomic_sync_timed.h

## Purpose
Adds timed variants of the generic atomic wait backend, allowing wait-unless predicates to stop after a relative timeout.

## Important APIs/Data Structures
Defines exported timed wait hooks `__atomic_wait_global_table_with_timeout` and `__atomic_wait_native_with_timeout`, `__atomic_wait_timed_backoff_impl`, and `__atomic_wait_unless_with_timeout`. Important structures are chrono durations, timeout nanosecond conversion, waitable traits, and backoff results.

## Control Flow
The timed helper polls first, then after the spin threshold computes remaining nanoseconds from the relative timeout minus elapsed time. It waits through native address wait or the global contention table when new sync is available. On platforms without new sync but with threads, it falls back to timed backoff polling. The function returns whether polling succeeded before timeout.

## Dependencies
Depends on waitable traits, contention type, memory order, chrono duration, addressof, poll/backoff utilities, timed backoff policy, decay traits, integer types, and `cstring`.

## Integration Points
Used by higher-level atomic timed wait facilities where available. It extends the same waitable trait protocol as `atomic_sync.h` and shares the new-sync ABI surface.

## Risks
Timeout conversion can underflow if elapsed exceeds requested duration. Availability guards mean behavior differs across platforms. Native/global wait paths must use the same contention address as notification.

## Test/Build Signals
Tests should cover immediate timeout, successful wake before timeout, native/global-table paths, fallback timed polling, very small durations, and stress cases around elapsed-time accounting.
