# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_vector.h

## Purpose
`sanitizer_vector.h` provides a minimal STL-like growable vector for sanitizer runtime code that cannot rely on the C++ standard library.

## Important APIs/Data Structures
The `Vector<T>` template exposes construction, destruction, `Reset()`, `Size()`, indexed access, `PushBack()`, `PushBack(const T&)`, `PopBack()`, and `Resize()`. Internal storage is represented by `begin_`, `end_`, and `last_` pointers.

## Control Flow
Mutating operations call `EnsureSize()` when needed. Capacity grows by 25 percent with an initial capacity of 16, data is copied with `internal_memcpy`, new slots are zeroed with `internal_memset`, and memory is managed with `InternalAlloc` and `InternalFree`.

## Dependencies
The header depends on sanitizer internal allocator and libc memory helpers, plus common debug checks from included sanitizer headers.

## Integration Points
It is a low-level container for sanitizer_common code paths that need simple dynamic arrays without constructors, destructors, exceptions, or STL allocation behavior.

## Risks
Element construction and destruction are not honored; `T` must be trivially copyable or otherwise safe for raw byte operations. Copy and assignment are declared private and undefined. Capacity growth copies the whole old capacity rather than only live elements, which assumes initialized/zeroed storage semantics.

## Test/Build Signals
Build signals are header-only compilation in sanitizer runtimes. Behavioral signals come from sanitizer vector and common container tests that exercise push, resize, reset, and bounds checks.
