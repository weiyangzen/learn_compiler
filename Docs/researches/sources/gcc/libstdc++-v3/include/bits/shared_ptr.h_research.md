# Research: sources/gcc/libstdc++-v3/include/bits/shared_ptr.h

## Purpose
`shared_ptr.h` is the public-facing libstdc++ wrapper over the lower-level ownership engine in `bits/shared_ptr_base.h`. It exposes `std::shared_ptr`, `std::weak_ptr`, `std::enable_shared_from_this`, ownership comparators, casts, hashing, and `make_shared` / `allocate_shared` entry points while delegating almost all lifetime mechanics to `__shared_ptr` and related internal types.

## Important APIs/data structures
- `template<typename _Tp> class shared_ptr : public __shared_ptr<_Tp>` is the standard API wrapper. It forwards construction, assignment, reset, aliasing, pointer casts, and observer operations to the base implementation.
- `template<typename _Tp> class weak_ptr : public __weak_ptr<_Tp>` is the non-owning observer wrapper with the standard `lock()` surface.
- `template<typename _Tp> class enable_shared_from_this` stores a mutable `weak_ptr<_Tp> _M_weak_this` and exposes `shared_from_this()` and, when enabled, `weak_from_this()`.
- Helper constraint aliases such as `_NonArray`, `_UnboundedArray`, `_BoundedArray`, and `_NotUnboundedArray` gate overload sets for scalar, bounded-array, unbounded-array, and overwrite forms.
- Free APIs include `get_deleter`, comparison operators, `swap`, `static_pointer_cast`, `const_pointer_cast`, `dynamic_pointer_cast`, `reinterpret_pointer_cast`, `allocate_shared`, `make_shared`, array `make_shared` variants, `allocate_shared_for_overwrite`, `owner_less`, `owner_hash`, and `owner_equal`.
- `hash<shared_ptr<_Tp>>` hashes the stored raw pointer, not ownership identity.

## Control flow
- Most constructors are thin wrappers that call `__shared_ptr<_Tp>` constructors. Ownership acquisition, reference count updates, and deleter storage all happen in `shared_ptr_base.h`.
- Aliasing constructors create a `shared_ptr` whose stored pointer differs from the owned object pointer while reusing the source control block.
- `shared_ptr(const weak_ptr&)` upgrades a weak reference by invoking the internal weak-to-shared promotion path, which throws `bad_weak_ptr` on expiry.
- `lock()` on `weak_ptr` uses the hidden `shared_ptr(const weak_ptr&, std::nothrow_t)` constructor, returning empty on failure instead of throwing.
- `make_shared` and `allocate_shared` route through private tag constructors. Array overloads first build `_Sp_counted_array_base` tags with element counts and optional fill values, then dispatch to internal array control-block constructors.
- `enable_shared_from_this` works because internal `__shared_ptr` construction detects an accessible base and writes the newly-created control block into `_M_weak_this`.

## Dependencies
- Direct includes are `<iosfwd>` and `bits/shared_ptr_base.h`.
- Feature coverage depends heavily on configuration macros from the base header:
  `__glibcxx_shared_ptr_arrays`, `__glibcxx_smart_ptr_for_overwrite`,
  `__glibcxx_enable_shared_from_this`, `__glibcxx_smart_ptr_owner_equality`,
  `__cpp_lib_three_way_comparison`, and deduction-guide support.
- RTTI is required for useful `get_deleter`; the no-RTTI path returns null.

## Integration points
- This header is the primary `memory` integration layer for users; it is intended to be included indirectly, not used as a standalone internal header.
- It consumes the internal control-block model (`__shared_ptr`, `__weak_ptr`, `__shared_count`) from `shared_ptr_base.h`.
- `shared_ptr_atomic.h` depends on this header for both deprecated free-function atomics and `atomic<shared_ptr<T>>` support.
- C++17/C++20/C++26 library features extend this header incrementally: three-way comparison, rvalue pointer casts, array overloads, overwrite creation, and owner-based hash/equality.

## Risks
- The public comparisons and `hash<shared_ptr>` operate on the stored pointer, not ownership identity; users expecting shared-ownership equivalence must use `owner_before` / `owner_less` and, in newer modes, `owner_hash` / `owner_equal`.
- Array overloads and overwrite overloads are macro-gated and version-gated, so behavior differs across language modes and hosted/freestanding builds.
- `enable_shared_from_this` only works when construction flows through a cooperating `shared_ptr`; manually creating stack objects or multiple unrelated control blocks still breaks the expected model.
- The aliasing constructors can safely extend lifetime but can also expose subobject pointers whose logical validity depends on the base object layout and user discipline.

## Test/build signals
- The file is mostly declarations and inline wrappers; correctness depends on successful template instantiation against `shared_ptr_base.h`.
- Numerous `_GLIBCXX_RESOLVE_LIB_DEFECTS` comments indicate conformance patches worth targeting in regression tests: constrained `unique_ptr` construction, missing rvalue cast overloads, `constinit atomic<shared_ptr<T>> a(nullptr)` compatibility, and newer owner-based operations.
- Build/config signals come from preprocessor gates: tests should cover C++11 baseline behavior, C++17 `weak_from_this` and deduction guides, C++20 array and overwrite support, and C++26 owner equality/hash APIs.
