# Research: sources/gcc/libstdc++-v3/include/experimental/bits/shared_ptr.h

## Purpose

This header implements the experimental Library Fundamentals v2 `shared_ptr` extensions for libstdc++, primarily adding TS-era array-aware compatibility and experimental namespace wrappers on top of the existing libstdc++ shared ownership machinery. It reuses the standard library's internal `__shared_ptr` / `__weak_ptr` implementation instead of defining a separate control-block system.

## Important APIs and Data Structures

- `template<typename _Tp> class shared_ptr`
  - Public experimental wrapper deriving from `__shared_ptr<_Tp>`.
  - Re-exposes shared ownership with constructor/assignment constraints tailored for the TS version, including compatibility with arrays and pointer-like unique pointers.
- `template<typename _Tp> class weak_ptr`
  - Wrapper deriving from `__weak_ptr<_Tp>`, with converting constructors and `lock()`.
- `template<typename _Tp> class enable_shared_from_this`
  - Experimental counterpart that stores a mutable `weak_ptr<_Tp>` and exposes `shared_from_this()` / `weak_from_this()`.
- Constraint aliases and constants:
  - `__sp_compatible_v`
  - `__sp_is_constructible_v`
  - `_SafeConv`, `_Compatible`, `_UniqCompatible`
  - These narrow participation of constructors and assignments to safe pointer conversions.
- Non-member APIs:
  - comparison operators with other `shared_ptr` instances and `nullptr`
  - cast helpers (`static_pointer_cast`, `dynamic_pointer_cast`, `const_pointer_cast`, `reinterpret_pointer_cast`)
  - `swap`, `get_deleter`, stream insertion, `owner_less`, atomic shared-pointer operations, and `std::hash` specialization

## Control Flow

- Construction delegates almost everything to the existing libstdc++ base classes:
  - raw-pointer, deleter, allocator, aliasing, weak, `auto_ptr` (deprecated), and `unique_ptr` constructors forward into `__shared_ptr`.
  - Constructors that create ownership from a real object pointer call `_M_enable_shared_from_this_with` afterward so `enable_shared_from_this` bases are wired to the new control block.
- `_M_enable_shared_from_this_with` is the key integration hook:
  - It uses ADL to detect an accessible and unambiguous `enable_shared_from_this` base through `__expt_enable_shared_from_this_base`.
  - If present, it seeds the base's `_M_weak_this` with an aliasing `shared_ptr` tied to the current control block.
  - Arrays are explicitly excluded from this path by `__has_esft_base`.
- `weak_ptr::lock()` constructs a non-throwing `shared_ptr` from the weak handle using the `std::nothrow_t` constructor.
- Pointer cast helpers preserve ownership by creating aliasing `shared_ptr` instances when the underlying cast succeeds.
- Atomic functions are thin forwarding wrappers around the standard library's shared-pointer atomic primitives.

## Dependencies

- Direct includes: `<memory>` and `<experimental/type_traits>`.
- Strong reliance on libstdc++ internals from `<memory>`:
  - `__shared_ptr`, `__weak_ptr`, `__shared_count`, `_Sp_make_shared_tag`, `_Sp_owner_less`, `__default_lock_policy`, and the `std::atomic_*` shared-pointer helpers.
- Uses experimental type-trait utilities such as `experimental::is_convertible_v`.
- Controlled by libstdc++ configuration macros such as `_GLIBCXX_USE_DEPRECATED`.

## Integration Points

- This file is the implementation layer behind `experimental/memory` for Fundamentals v2 smart pointers.
- It intentionally interoperates with existing standard smart-pointer infrastructure instead of forking semantics:
  - ownership, control blocks, deleter storage, and atomic operations all come from the standard implementation.
- `enable_shared_from_this` integration uses ADL and aliasing constructors, making it a key touchpoint between user-defined class hierarchies and library ownership machinery.
- `owner_less<void>` with `is_transparent` supports heterogeneous associative-container lookup across `shared_ptr` and `weak_ptr`.
- The hash specialization integrates experimental `shared_ptr` with unordered containers by hashing the stored pointer address.

## Risks

- Correctness depends heavily on inherited internals:
  - Any change in libstdc++ base-class behavior or private contracts could break the experimental wrapper even if this header remains unchanged.
- The `unique_ptr` constructor comment admits an assumption that converting `__r.get()` to `this->get()` and back is a safe round trip; that may not hold for all fancy-pointer cases.
- `enable_shared_from_this` detection is SFINAE- and ADL-based, so ambiguous inheritance or inaccessible bases can silently disable the hookup path.
- Deprecated `auto_ptr` support remains conditionally compiled, increasing surface area and maintenance burden in builds that still enable it.
- The file exposes many comparison and atomic wrappers but implements little new logic there; behavioral bugs would likely manifest as subtle mismatches with the standard `shared_ptr` rather than obvious local failures.

## Test/Build Signals

- The header is enabled only for `__cplusplus >= 201402L`.
- Build coverage should include:
  - plain object `shared_ptr`,
  - array-compatible conversions,
  - `unique_ptr` adoption,
  - `enable_shared_from_this` inheritance cases,
  - `weak_ptr::lock()` success and expiration,
  - atomic shared-pointer operations.
- `_GLIBCXX_USE_DEPRECATED` introduces an optional deprecated path that should be compiled separately if that support still matters.
- Because the implementation is mostly inline wrappers around base classes, compile-time substitution failures and linkage/ABI issues are likely to be the first signals when contracts drift.
