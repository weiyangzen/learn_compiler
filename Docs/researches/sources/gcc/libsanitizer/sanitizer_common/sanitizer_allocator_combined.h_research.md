# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_allocator_combined.h

## Purpose
This header implements `CombinedAllocator`, the composition layer that turns a primary size-class allocator plus a secondary mmap allocator into a full allocator suitable for sanitizer runtimes.

## Important APIs/data structures
- `CombinedAllocator<PrimaryAllocator, LargeMmapAllocatorPtrArray>`.
- `AllocatorCache` alias sourced from the primary allocator.
- `SecondaryAllocator` alias instantiated as `LargeMmapAllocator<...>`.
- Core methods: `Init`, `Allocate`, `Deallocate`, `Reallocate`, `PointerIsMine`, `GetBlockBegin`, `GetActuallyAllocatedSize`, `ForEachChunk`, and `ForceLock`/`ForceUnlock`.

## Control flow
`Allocate` normalizes zero-sized allocations to 1 byte, checks for size+alignment overflow, rounds size for primary allocations when needed, then chooses primary or secondary based on `primary_.CanAllocate`. `Reallocate` allocates a fresh block, copies `min(old,new)` bytes, and frees the old pointer. Cache lifecycle is forwarded to the primary allocator, while stats and `ForEachChunk` aggregate over both backends.

## Dependencies
This file must be included from `sanitizer_allocator.h` and depends on the transitive availability of primary/secondary allocator types, stats, and utility functions.

## Integration points
`sanitizer_allocator_internal.h` uses this template to define the runtime’s internal allocator. Other sanitizer allocators can also use it to combine a tuned primary allocator with the standard secondary path.

## Risks
The primary/secondary split assumes `CanAllocate` accurately encodes both size and alignment capability. Lock ordering in `ForceLock`/`ForceUnlock` must stay stable across both allocators, and the deliberate `malloc(0) -> 1` behavior may matter for ABI-sensitive callers.

## Test/build signals
This is header-only template code, so instantiation tests matter more than standalone compilation. The comments around alignment and Darwin introspection are good signals for edge-case tests: aligned allocations, secondary fallbacks, and full-heap iteration under forced locks.
