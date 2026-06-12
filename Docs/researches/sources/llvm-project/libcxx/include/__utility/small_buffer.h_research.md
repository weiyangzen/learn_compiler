# Research: sources/llvm-project/libcxx/include/__utility/small_buffer.h

## Purpose
Implements a C++23 internal small-buffer optimization utility for type-erased objects.

## Important APIs/Data Structures
`__small_buffer<BufferSize, BufferAlignment>` exposes `__fits_in_buffer<T>`, `__get<T>`, `__alloc<T>`, `__dealloc<T>`, and `__construct<T>(args...)`.

## Control Flow
If a decayed stored type is trivially move constructible/destructible and fits size/alignment limits, it is constructed in local byte storage. Otherwise a heap allocation is stored as a pointer inside the buffer. Construction uses `__exception_guard` to deallocate on failure.

## Dependencies
Uses `byte`, `size_t`, `construct_at`, low-level allocate/deallocate, `launder`, decay and triviality traits, `exception_guard`, and `forward`.

## Integration Points
Designed for type-erasing facilities such as `move_only_function` that need local storage without losing trivial relocation properties.

## Risks
Users must manage destruction because the buffer does not know the stored type. Incorrect `__get` type or missing `__dealloc` for heap cases causes undefined behavior or leaks.

## Test/Build Signals
Tests should cover in-buffer and heap paths, alignment thresholds, throwing constructors, deallocation, move relocation assumptions, and C++23 gating.
