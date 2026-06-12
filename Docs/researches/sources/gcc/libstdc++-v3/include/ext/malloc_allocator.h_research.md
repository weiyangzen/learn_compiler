# Research: sources/gcc/libstdc++-v3/include/ext/malloc_allocator.h

## Purpose
This header implements `malloc_allocator`, a standard-style allocator that sources storage from `malloc`/`free` rather than `operator new`/`operator delete`.

## Important APIs/Data Structures
- `malloc_allocator<_Tp>`: the allocator type.
- `allocate(size_type __n, const void* = 0)`: main allocation entry point.
- `deallocate(_Tp* __p, size_type)`: frees through `std::free`.
- `_M_max_size()`: internal size bound helper.
- `propagate_on_container_move_assignment = std::true_type` in modern modes.

## Control Flow
- `allocate(n)` first rejects incomplete types in C++11+, then checks for size overflow and throws either `bad_array_new_length` or `bad_alloc`.
- For over-aligned types, it prefers `aligned_alloc` when the platform and language mode support it; otherwise it falls back to `malloc`.
- If plain `malloc` is used under the aligned-allocation compatibility path, the returned pointer is checked for sufficient alignment and rejected with `bad_alloc` if unsuitable.
- `deallocate` always calls `free`.
- In pre-C++20-style allocator mode, `construct`, `destroy`, `address`, and `max_size` are exposed explicitly.

## Dependencies
- `<cstdlib>`, `<cstddef>`, `<new>`, `<bits/new_throw.h>`, `<bits/move.h>`.
- `<type_traits>` in C++11-and-later modes.

## Integration Points
- Can be used by allocator-aware containers that need to guarantee C `malloc` semantics rather than the library's configured `std::allocator` backend.
- Serves as a sibling to `new_allocator`, letting users choose an allocation primitive explicitly.

## Risks
- Over-aligned support is platform-sensitive; `aligned_alloc` availability and alignment guarantees from `malloc` vary by target and standard library configuration.
- `malloc` does not run constructors, so correct object lifetime still depends on container or allocator-traits callers.
- Size overflow logic is subtle but important; regressions here can produce under-allocation bugs.

## Test/Build Signals
- Good coverage should include zero-size allocation, overflow rejection, and over-aligned type allocation.
- Build behavior varies by `__cpp_aligned_new`, `_GLIBCXX_HAVE_ALIGNED_ALLOC`, and language standard.
- Equality always returns `true`, matching stateless allocator expectations.
