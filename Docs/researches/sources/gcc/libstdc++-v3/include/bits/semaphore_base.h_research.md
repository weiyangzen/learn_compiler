# Research: sources/gcc/libstdc++-v3/include/bits/semaphore_base.h

## Purpose
This header provides the internal semaphore implementation used by `<semaphore>`. It offers both a generic atomic-wait-based semaphore and a platform-wait-optimized specialization, then selects between them with `_Semaphore_impl`.

## Important APIs and Data Structures
- `std::__semaphore_impl` is the generic implementation using an atomic-like counter plus `__atomic_wait_address` helpers.
- `std::__platform_semaphore_impl<_Binary>` is the optimized implementation for platforms that support the library’s platform-wait path.
- `_Semaphore_impl<_Max, _Tp>` is the alias that chooses generic vs platform implementation based on wait-type support and max-count fit.
- Shared operations are `_M_acquire`, `_M_try_acquire`, `_M_try_acquire_until`, `_M_try_acquire_for`, and `_M_release`.
- Internal helper `_Available` caches observed counter values for the generic implementation’s wait predicate.

## Control Flow
- `_M_do_try_acquire` is the core CAS-based decrement step; it fails immediately if the counter is zero or if a competing thread changed the value first.
- `_M_acquire` loops until decrement succeeds, blocking with atomic wait primitives when the observed value is zero.
- `_M_try_acquire` does a bounded retry/spin sequence under contention before falling back to a zero-duration wait probe.
- Timed acquire paths repeatedly wait until a deadline or duration expires, then retry acquisition.
- `_M_release` increments the counter with release ordering and notifies waiters when transitioning from zero to a positive count.
- The platform specialization makes different fast-path assumptions, especially for binary semaphores.

## Dependencies
- Includes `bits/version.h`, `bits/atomic_base.h`, `bits/chrono.h`, `bits/atomic_timed_wait.h`, and `ext/numeric_traits.h`.
- Feature-gated by `__glibcxx_semaphore`, which in turn depends on hosted mode and atomic-wait support.
- Uses `__detail::__platform_wait_t`, `__platform_wait_alignment`, and the internal atomic wait/notify primitives.

## Integration Points
- This is the low-level engine for public counting and binary semaphores in `<semaphore>`.
- The alias-based selection allows higher-level semaphore wrappers to ignore platform details while still using the best available wait primitive.
- Chrono-based timed APIs here map directly to user-facing timed acquire operations.

## Risks
- Fairness is not guaranteed; both implementations are optimized around progress and contention handling, not strict FIFO wake order.
- The binary specialization optimistically treats `_M_get_current()` as `1`, which is explicitly “not necessarily true” but chosen for speed.
- Memory ordering choices (`acquire` on successful acquire, `release` on release) are fundamental correctness points for synchronization semantics.
- Because this code depends on internal wait primitives, platform-specific bugs can appear even when the semaphore logic itself looks correct.

## Test and Build Signals
- Entire header is feature-gated and only participates when semaphore support is enabled.
- The existence of both generic and platform-specialized implementations suggests tests should cover both code paths where possible.
- Timed wait behavior, zero-to-positive wakeups, and contention-heavy `try_acquire` scenarios are the strongest runtime validation targets.
