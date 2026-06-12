# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_allocator_internal.h

## Purpose

This header declares the sanitizer runtime's internal allocator. It provides allocation primitives used by sanitizer infrastructure itself, avoiding dependence on intercepted user allocation functions.

## Important APIs/Data Structures

`InternalSizeClassMap` aliases `CompactSizeClassMap`. `AP32` defines parameters for a 32-bit primary allocator over `SANITIZER_MMAP_BEGIN` and `SANITIZER_MMAP_RANGE_SIZE`, with zero metadata and `NoOpMapUnmapCallback`. `PrimaryInternalAllocator` is `SizeClassAllocator32<AP32>`, and `InternalAllocator` is a `CombinedAllocator` using that primary plus `LargeMmapAllocatorPtrArrayStatic` for large allocations. Public functions include `InternalAlloc`, `InternalRealloc`, `InternalReallocArray`, `InternalCalloc`, `InternalFree`, `InternalAllocatorLock`, `InternalAllocatorUnlock`, and `internal_allocator`.

## Control Flow

This header only declares the allocator shape and entry points. Callers allocate through the `Internal*` functions, optionally passing an `InternalAllocatorCache`. The combined allocator decides whether a request goes to the primary size-class allocator or the secondary mmap allocator.

## Dependencies

It includes `sanitizer_allocator.h` for the primary, secondary, and combined allocator templates, and `sanitizer_internal_defs.h` for sanitizer types and platform constants.

## Integration Points

The internal allocator is used by common runtime code such as module metadata, internal strings/vectors, initialization helpers, and `DlSymAllocator`. It is also a foundation for code paths that must not call intercepted libc allocation routines.

## Risks

Because sanitizer runtime code may use this allocator during early initialization or error reporting, recursion and initialization order matter. The chosen 32-bit-style primary and static secondary chunk array constrain behavior in memory-constrained or internal-only scenarios. Misuse from user allocation hooks can lead to allocator reentrancy.

## Test/Build Signals

Signals include sanitizer runtime initialization tests, tests that allocate while interceptors are active, compiler-rt builds for 32-bit and 64-bit targets, and stress tests that exercise internal allocation, reallocation, calloc overflow, and locking.
