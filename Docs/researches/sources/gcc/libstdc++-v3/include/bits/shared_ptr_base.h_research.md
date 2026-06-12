# Research: sources/gcc/libstdc++-v3/include/bits/shared_ptr_base.h

## Purpose
`shared_ptr_base.h` is the implementation core of libstdc++ shared ownership. It defines the control-block hierarchy, reference-count algorithms, pointer-access adapters, internal `__shared_ptr` / `__weak_ptr` classes, `enable_shared_from_this` plumbing, ownership ordering, and factory helpers used by the public `shared_ptr` interface.

## Important APIs/data structures
- `bad_weak_ptr` and `__throw_bad_weak_ptr()` define the promotion failure path from weak to shared ownership.
- `_Mutex_base<_Lp>` and `_Sp_counted_base<_Lp>` parameterize the control block over lock policy (`_S_single`, `_S_mutex`, `_S_atomic`). `_Sp_counted_base` owns `_M_use_count` and `_M_weak_count` and declares virtual `_M_dispose`, `_M_destroy`, and `_M_get_deleter`.
- Concrete control blocks include:
  `_Sp_counted_ptr` for plain owned pointers,
  `_Sp_counted_deleter` for custom deleter/allocator pairs,
  `_Sp_counted_ptr_inplace` for `make_shared` / `allocate_shared`,
  `_Sp_counted_array` and `_Sp_counted_array_base` for shared arrays.
- `__shared_count<_Lp>` and `__weak_count<_Lp>` are small value objects holding `_Sp_counted_base<_Lp>*` and managing increments/releases.
- `__shared_ptr_access` provides the mode-specific `operator*`, `operator->`, and `operator[]` behavior for scalar, `void`, and array instantiations.
- `__shared_ptr<_Tp, _Lp>` stores `element_type* _M_ptr` plus `__shared_count<_Lp> _M_refcount`.
- `__weak_ptr<_Tp, _Lp>` stores the observed raw pointer plus `__weak_count<_Lp>`.
- `__enable_shared_from_this<_Tp, _Lp>` and the ADL helper `__enable_shared_from_this_base(...)` connect object construction to `shared_from_this`.

## Control flow
- Constructing `__shared_ptr` from a raw pointer builds an appropriate `__shared_count` control block, stores the pointer, and then calls `_M_enable_shared_from_this_with`.
- `__shared_count` constructors choose among several control-block strategies:
  direct `_Sp_counted_ptr`,
  `_Sp_counted_deleter` when a custom deleter or allocator is supplied,
  `_Sp_counted_ptr_inplace` for `allocate_shared`,
  `_Sp_counted_array` for array forms,
  and conversion constructors from `unique_ptr`, `auto_ptr`, or `__weak_count`.
- Reference-count release flows through `_Sp_counted_base::_M_release()`. When the shared count drops to zero, `_M_release_last_use()` calls virtual `_M_dispose()`, fences if needed, then decrements `_M_weak_count` and destroys the control block when the last weak reference is gone.
- Weak release uses `_M_weak_release()` and can destroy the control block even after the object itself was already disposed.
- `__shared_ptr(const __weak_ptr&)` promotes by building `__shared_count` from `__weak_count`; the throwing and nothrow variants differ only in the handling of expired state.
- `make_shared` / `allocate_shared` use private tag constructors so the object storage lives inside or alongside the control block, minimizing allocations and preserving strong exception guarantees.
- Array support computes element counts, allocates a tail region for the control block, initializes elements according to fill/default/overwrite mode, then constructs `_Sp_counted_array` in the tail.
- Ownership comparison methods (`owner_before`, owner equality/hash when enabled) compare control-block identity rather than stored pointer value.

## Dependencies
- Includes span allocator, exception, hashing, function, unique_ptr, aligned buffer, and concurrency infrastructure: `bits/allocated_ptr.h`, `bits/allocator.h`, `bits/exception_defines.h`, `bits/functional_hash.h`, `bits/refwrap.h`, `bits/stl_function.h`, `bits/unique_ptr.h`, `ext/aligned_buffer.h`, `ext/atomicity.h`, `ext/concurrence.h`, and C++20 helpers such as `<compare>` and `<bits/align.h>`.
- The implementation depends on `__gnu_cxx` lock-policy primitives, atomic add/exchange helpers, and synchronization macros from libstdc++ configuration headers.
- Optional feature blocks are gated by `__glibcxx_atomic_shared_ptr`, `__glibcxx_shared_ptr_arrays`, `__glibcxx_smart_ptr_for_overwrite`, `__glibcxx_out_ptr`, and `__glibcxx_smart_ptr_owner_equality`.

## Integration points
- `shared_ptr.h` exposes the standard wrappers directly on top of `__shared_ptr`, `__weak_ptr`, and the factory tags defined here.
- `shared_ptr_atomic.h` reaches into `__shared_count` / `__weak_count` internals and relies on friendship granted under `__glibcxx_atomic_shared_ptr`.
- `unique_ptr` and deprecated `auto_ptr` conversions are implemented here, not in the public wrapper.
- Variant support, owner-based comparators, and deleter introspection all depend on this file’s internal representation.

## Risks
- This header centralizes all lifetime correctness. Any mismatch between `_M_ptr` and `_M_refcount`, or any bug in `_M_release` / `_M_add_ref_lock_nothrow`, would affect every `shared_ptr` operation.
- The lock-policy split means there are materially different concurrency implementations for single-threaded, mutex-based, and atomic builds; all three paths need coverage.
- Array allocation is subtle because the control block is manually placed in array tail storage with alignment adjustment. Off-by-one or alignment bugs would be catastrophic.
- `enable_shared_from_this` only works when the internal base-detection logic sees an accessible and unambiguous base; arrays are explicitly excluded.
- `get_deleter` relies on RTTI and special-case fake type information for in-place `make_shared` control blocks, which is delicate ABI-facing behavior.

## Test/build signals
- The file contains many cold-path and defect-resolution notes, suggesting regression tests should target exceptional construction, promotion from expired weak pointers, custom deleters, in-place allocation, and array ownership.
- Build-mode coverage matters: C++11 baseline, C++20 array/overwrite paths, and C++26 owner-based hash/equality paths each enable distinct code.
- Sanitizer-friendly synchronization hooks (`_GLIBCXX_SYNCHRONIZATION_HAPPENS_*`) and explicit fences indicate concurrency semantics are an intended validation target.
- The file’s strong exception guarantees are visible in guarded allocation helpers (`std::__allocate_guarded`, `__allocated_ptr`) and should be exercised with throwing allocators/constructors.
