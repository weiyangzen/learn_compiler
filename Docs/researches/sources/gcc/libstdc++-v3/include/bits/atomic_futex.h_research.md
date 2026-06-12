# Research: sources/gcc/libstdc++-v3/include/bits/atomic_futex.h

## Purpose
This header provides an internal waitable unsigned integer abstraction that uses Linux futexes when available and falls back to mutex-plus-condition-variable waiting otherwise. It is a bridge between atomic state and blocking wait/notify behavior.

## Important APIs/data structures
- `struct __atomic_futex_unsigned_base`
  - Declares low-level futex wait helpers for realtime and steady-clock deadlines.
  - Declares static `_M_futex_notify_all`.
- `template<unsigned _Waiter_bit = 0x80000000> class __atomic_futex_unsigned`
  - Primary futex-backed implementation when `_GLIBCXX_HAVE_LINUX_FUTEX` and lock-free `atomic<int>` support are present.
  - Stores `atomic<unsigned> _M_data` at offset 0, with `_Waiter_bit` reserved to mark waiter presence.
  - Main operations: `_M_load`, `_M_load_when_not_equal`, `_M_load_when_equal`, timed wait variants, and `_M_store_notify_all`.
- Fallback `__atomic_futex_unsigned`
  - Stores plain `unsigned _M_data`, `mutex _M_mutex`, and `condition_variable _M_condvar`.
  - Exposes the same API surface but implements it under a lock.

## Control flow
- Futex-backed path:
  - Reads the current value with `_M_load`, masking out `_Waiter_bit`.
  - For blocking operations, helper loops set `_Waiter_bit` with `fetch_or`, call a futex wait function against the combined value, then reload.
  - Exit conditions depend on whether timeout occurred or whether the observed value now matches or differs from the target predicate.
  - Timed waits normalize arbitrary clock deadlines into either realtime or monotonic wait arguments, depending on overload.
  - `_M_store_notify_all` uses `exchange`; only if the old value carried `_Waiter_bit` does it call `_M_futex_notify_all`.
- Fallback path:
  - Serializes all reads and writes under `unique_lock<mutex>`.
  - Uses `condition_variable::wait`, `wait_for`, and `wait_until` loops/predicates.
  - Always notifies all waiters after storing a new value.

## Dependencies
- `<atomic>` for `atomic<unsigned>` and memory orders.
- `<mutex>` and `<condition_variable>` only when the futex path is unavailable.
- `<bits/chrono.h>` for deadline and duration conversions.
- Configuration macros `_GLIBCXX_HAS_GTHREADS`, `_GLIBCXX_HAVE_LINUX_FUTEX`, and `ATOMIC_INT_LOCK_FREE` determine which implementation exists.

## Integration points
- Provides an internal blocking primitive for atomic-related facilities that need efficient wait/notify semantics without exposing futex details in higher-level headers.
- The API shape mirrors atomic wait use cases: wait until equal, wait until not equal, timed waits, and store-plus-notify.
- Platform abstraction is local to this header, letting higher layers use one interface regardless of whether futexes or condition variables back it.

## Risks
- `_Waiter_bit` steals one bit from the user-visible value domain; correctness depends on consistent masking and exchange behavior.
- Several comments note missing optimizations such as spin-wait first and timeout adaptation, so performance behavior is intentionally incomplete rather than fully tuned.
- The fallback implementation is semantically broader than the futex path because it serializes through a mutex and effectively provides sequential consistency for all accesses.
- This code is strongly platform-conditional, so bugs can hide in rarely compiled paths.

## Test/build signals
- Major build gates: `_GLIBCXX_HAS_GTHREADS`, `_GLIBCXX_HAVE_LINUX_FUTEX`, and `ATOMIC_INT_LOCK_FREE > 1`.
- Timed wait overloads exercise both `system_clock` and `steady_clock` conversions.
- The futex-backed version depends on the atomic data member being lock-free and at offset 0, which is documented in comments as a structural requirement.
- No direct tests are embedded; build coverage across futex-capable and fallback targets is the key signal.
