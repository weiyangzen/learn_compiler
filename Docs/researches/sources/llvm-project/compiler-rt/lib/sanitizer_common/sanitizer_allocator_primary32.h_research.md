# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_allocator_primary32.h

## Purpose

This header implements `SizeClassAllocator32`, the sanitizer primary allocator optimized for 32-bit address spaces. It divides the configured mmap range into fixed-size regions, dedicates each region to one size class, and serves small allocations through transfer batches.

## Important APIs/Data Structures

`SizeClassAllocator32FlagMasks` enables random chunk shuffling and a separate size class for transfer batches. `SizeClassAllocator32<Params>` consumes `Params` fields for address space, metadata size, size-class map, region size, callbacks, and flags. `TransferBatch` stores a linked-list node, a count, and an array of cached chunk pointers. `SizeClassInfo` stores a per-class spin mutex, free-list of transfer batches, and random state. `ByteMap` maps possible region IDs to size classes.

## Control Flow

`Init` initializes the region map and per-class metadata. `AllocateBatch` locks a size class, populates the free list if empty, and pops one batch. `PopulateFreeList` maps a new aligned region, computes chunk count from `kRegionSize / (size + metadata)`, optionally seeds randomization, groups chunks into small shuffle arrays, and calls `PopulateBatches`. `PopulateBatches` optionally shuffles chunk addresses, creates or fills `TransferBatch` objects, and appends full batches to the class free list. Deallocation returns batches through `DeallocateBatch`. Pointer queries derive the region ID from the address and consult `possible_regions`.

## Dependencies

The file is included by `sanitizer_allocator.h` and depends on size-class maps, local cache code, `AllocatorStats`, `IntrusiveList`, `StaticSpinMutex`, mmap helpers, random helpers, and `MapUnmapCallback`.

## Integration Points

`SizeClassAllocator32` is used as a primary allocator in combined allocators, including the internal allocator. Its `AllocatorCache` is `SizeClassAllocator32LocalCache`, which calls `AllocateBatch` and `DeallocateBatch`. Metadata access supports sanitizers that store per-chunk state.

## Risks

The allocator assumes region-size alignment and a finite configured address space. Region ownership is represented by a byte map, so incorrect region ID computation or sign-extended address handling can misclassify pointers. Release-to-OS is intentionally not implemented here. Batch objects may be stored inside user chunks or in a separate batch class, so batch-class policy must remain consistent with cache logic.

## Test/Build Signals

Useful signals are compiler-rt allocator tests on 32-bit targets, internal allocator tests, random-shuffle configurations, metadata-enabled sanitizer builds, and `ForEachChunk`/Darwin malloc-zone introspection tests that require forced allocator locking.
