# Research: sources/llvm-project/libcxx/src/include/sso_allocator.h

## Purpose

`sso_allocator.h` defines `std::__sso_allocator`, an internal allocator that can satisfy one allocation from an embedded small buffer before falling back to `std::allocator`. It is intended for libc++ internals that need allocator semantics with a small-storage optimization.

## Important APIs and Data Structures

- `__sso_allocator<void, _Np>` supplies allocator traits support for `void`.
- `__sso_allocator<_Tp, _Np>` stores `alignas(_Tp) std::byte buf_[sizeof(_Tp) * _Np]` and a `bool __allocated_`.
- `allocate()` returns the embedded buffer when unused and `__n <= _Np`; otherwise it delegates to `allocator<_Tp>()`.
- `deallocate()` resets the embedded allocation flag or delegates to `allocator<_Tp>()`.
- `rebind`, `max_size()`, equality, and inequality provide allocator compatibility operations.

## Control Flow

Construction starts with the embedded buffer marked free. Allocation first checks whether the buffer is unused and large enough; the first qualifying allocation consumes it. Deallocation compares the returned pointer with the embedded buffer address to decide whether to clear `__allocated_` or pass through to the standard allocator.

## Dependencies

The header includes `<__config>`, `<cstddef>`, `<memory>`, `<new>`, and `<type_traits>`. It uses libc++ visibility macros and `std::byte`, `std::allocator`, and alignment support.

## Integration Points

This allocator can be used by internal containers or temporary buffers that benefit from avoiding heap allocation for small sizes while preserving allocator-shaped APIs. The `rebind` member supports allocator-aware code that rebinds across value types with the same embedded capacity.

## Risks

The allocator owns only one inline allocation at a time; concurrent or multiple small allocations fall back or can expose misuse if allocator copies are assumed to share state. Equality compares buffer addresses, so copied allocators are intentionally distinct. Pointer casts to `&buf_` rely on alignment and object lifetime expectations matching allocator consumers.

## Test and Build Signals

Build signals include compilation under allocator traits and rebound allocator use. Runtime signals include tests where small allocations avoid heap storage, second simultaneous allocations fall back, deallocation restores small-buffer availability, and containers using copied allocators do not assume interchangeable storage.
