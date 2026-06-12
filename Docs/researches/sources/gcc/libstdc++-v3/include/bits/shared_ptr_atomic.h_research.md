# Research: sources/gcc/libstdc++-v3/include/bits/shared_ptr_atomic.h

## Purpose
`shared_ptr_atomic.h` provides libstdc++'s atomic access layer for shared ownership types. It contains both the older deprecated free functions such as `atomic_load(shared_ptr*)` and the newer `std::atomic<shared_ptr<T>>` / `std::atomic<weak_ptr<T>>` specializations used in C++20 and later hosted builds.

## Important APIs/data structures
- `_Sp_locker` is the legacy lock helper used by deprecated free-function atomic operations. Under `__GTHREADS` it hashes addresses to one or two lock keys; in non-threaded builds it degenerates to a no-op stub.
- Deprecated free functions include `atomic_is_lock_free`, `atomic_load[_explicit]`, `atomic_store[_explicit]`, `atomic_exchange[_explicit]`, and strong/weak `atomic_compare_exchange_*` for both `shared_ptr` and `__shared_ptr`.
- `template<typename _Tp> class _Sp_atomic` is the core implementation used by `atomic<shared_ptr<_Tp>>` and `atomic<weak_ptr<_Tp>>`.
- `_Sp_atomic::_Atomic_count` stores the internal control-block pointer in an integer with the low bit reserved as a lock bit. It supplies `lock`, `unlock`, `_M_swap_unlock`, optional `_M_wait_unlock`, `notify_one`, and `notify_all`.
- `atomic<shared_ptr<_Tp>>` and `atomic<weak_ptr<_Tp>>` are thin standard wrappers over `_Sp_atomic`.

## Control flow
- Deprecated free functions lock around an existing non-atomic `shared_ptr` object with `_Sp_locker`, then perform copy/swap/compare-exchange directly on the object.
- Stores intentionally use `swap` so the old pointee is destroyed after leaving the lock, avoiding destruction while the lock is held.
- The modern atomic implementation keeps `_M_ptr` separate from an atomically-managed encoded control-block pointer. A load acquires the lock bit, snapshots `_M_ptr`, increments the control block through `_S_add_ref`, and unlocks.
- `compare_exchange_strong` locks, compares both the stored raw pointer and the control-block pointer, then either installs the desired value or refreshes `expected` with a newly-retained snapshot.
- `exchange` is implemented as a locked swap.
- When `__glibcxx_atomic_wait` is enabled, `wait` first checks whether both pointer and control block still match the old value; if so it blocks via `std::__atomic_wait_address`, rechecking both fields after wakeups because `_M_ptr` is not embedded in the atomic integer.
- Destruction of `_Atomic_count` releases the retained shared or weak reference held by the atomic object itself.

## Dependencies
- Direct dependencies are `bits/atomic_base.h` and `bits/shared_ptr.h`.
- ThreadSanitizer integration is optional via `<sanitizer/tsan_interface.h>` and a set of `_GLIBCXX_TSAN_MUTEX_*` annotation macros.
- Modern atomics are compiled only under `__glibcxx_atomic_shared_ptr`; wait/notify support is further gated by `__glibcxx_atomic_wait`.
- Legacy lock-freedom checks depend on `__GTHREADS` and `__gthread_active_p()`.

## Integration points
- The header bridges public `shared_ptr` APIs with libstdc++ atomic primitives and internal control-block operations such as `_M_add_ref_copy`, `_M_release`, and `_M_weak_release`.
- `atomic<shared_ptr>` and `atomic<weak_ptr>` integrate with the C++20 atomic waiting model through `wait`, `notify_one`, and `notify_all`.
- The deprecated free-function API exists for backward compatibility, but the header explicitly steers callers toward `std::atomic<std::shared_ptr<T>>`.

## Risks
- `is_lock_free()` is always false for the `atomic<shared_ptr>`/`atomic<weak_ptr>` specializations; the implementation is logically atomic but not lock-free.
- Correctness depends on the low-bit lock encoding being valid for control-block pointers; the code asserts alignment is greater than one to guarantee this.
- The implementation must keep `_M_ptr` and the control-block pointer coherent. The compare-exchange and wait paths compare both fields to avoid false matches when only one changes.
- Memory-order validation is only partially enforced with assertions and documented preconditions. Misuse in unsupported memory orders may not be diagnosed in release builds.
- The older `_Sp_locker` free-function path serializes via external locks and has different performance/debugging characteristics from the C++20 specialization path.

## Test/build signals
- Strong signals include the presence of `_GLIBCXX20_DEPRECATED_SUGGEST` on legacy APIs and the `is_always_lock_free = false` constant on the standard specialization path.
- Wait/notify behavior needs dedicated coverage only when `__glibcxx_atomic_wait` is enabled; otherwise those members are absent.
- TSAN annotations indicate the implementation expects race-detector validation and has hand-rolled synchronization worth stressing in sanitizer builds.
- Compatibility tests should cover load/store/exchange/CAS on both `shared_ptr` and `weak_ptr`, destruction after atomic replacement, and null-assignment behavior added by the LWG 3893 note.
