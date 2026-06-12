# Research: sources/llvm-project/libcxx/include/__cxx03/__atomic/atomic_sync.h

## Purpose
`atomic_sync.h` implements the shared wait/notify backend used by C++20-style atomic waiting APIs backported into the C++03 header partition.

## Important APIs/Data Structures
Important APIs include `__atomic_waitable_traits`, `__atomic_waitable`, `__atomic_wait_poll_impl`, `__atomic_wait_backoff_impl`, exported `__cxx_atomic_notify_one/all`, platform wait/monitor declarations, `__atomic_wait_unless`, `__atomic_notify_one`, `__atomic_notify_all`, and `__atomic_wait`.

## Control Flow
Wait operations build a poll predicate that repeatedly atomically loads the watched value and compares it with the old value. When platform wait is available, the backoff path monitors a contention address and sleeps until notification; otherwise it falls back to spinning/yielding through thread polling. Notify functions compute the same contention address and wake one or all waiters.

## Dependencies
It depends on availability annotations, contention type definitions, memory-order definitions, chrono nanoseconds, thread polling/backoff support, type traits, config, and exported runtime support functions.

## Integration Points
The header connects `atomic<T>` and `atomic_flag` waitable traits to libc++ runtime wait/notify symbols. It is the synchronization bridge between header-only atomic objects and platform-specific blocking primitives.

## Risks
Correctness depends on the load predicate, contention address, and notify address matching exactly. Availability gates must reflect runtime symbols, and fallback spinning can affect performance on platforms without atomic wait support.

## Test/Build Signals
Build signals include exported symbol declarations and trait instantiation for waitable atomics. Test signals include blocking until value changes, no missed notify-one/all wakeups, fallback behavior with `_LIBCPP_HAS_NO_THREADS`, and memory-order diagnostic coverage.
