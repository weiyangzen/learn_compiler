# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_allocator_combined.h

## Purpose
Defines the templated combined sanitizer allocator that routes small/regular allocations to a primary size-class allocator and large or alignment-sensitive allocations to a secondary mmap allocator.

## Important APIs/Data Structures
Defines template `CombinedAllocator<PrimaryAllocator, LargeMmapAllocatorPtrArray>`, aliases `AllocatorCache` and `SecondaryAllocator`, and methods for initialization, allocation, deallocation, reallocation, metadata lookup, block lookup, size queries, stats, cache lifecycle, lock/unlock, release-to-OS, and chunk iteration.

## Control Flow
Allocation normalizes zero-size requests to one byte, checks size+alignment overflow, rounds size when alignment exceeds 8, selects primary when it can satisfy size/alignment, otherwise uses secondary with original size, and verifies alignment. Reallocation handles null and zero-size cases, allocates a new block, copies min(old,new), then frees the old block. Deallocation dispatches by pointer ownership. Locking locks primary then secondary and unlocks in reverse.

## Dependencies
Must be included from `sanitizer_allocator.h`. Depends on `LargeMmapAllocator`, primary allocator API shape, allocator stats, sanitizer reporting, memory copy, and helper functions such as `RoundUpTo`, `Min`, and `CHECK`.

## Integration Points
Used to instantiate sanitizer runtime allocators, including the internal allocator composed in sanitizer_common. Frontend malloc implementations typically add policy, quarantine, and reporting around this lower-level allocator.

## Risks
Primary and secondary ownership checks must be accurate or deallocation/metadata routing corrupts allocator state. Alignment rounding can increase primary allocation size. `Reallocate` deallocates the old pointer even if copying succeeds but returns null if new allocation fails, matching realloc-like but policy-sensitive behavior.

## Test/Build Signals
Allocator tests should cover primary/secondary routing, alignment, zero-size allocation, overflow rejection, realloc copy size, metadata queries, cache destruction, and forced locking/introspection.

