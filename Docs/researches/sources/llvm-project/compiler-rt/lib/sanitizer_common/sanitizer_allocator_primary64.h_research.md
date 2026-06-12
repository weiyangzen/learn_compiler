# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_allocator_primary64.h

## Purpose

This header implements `SizeClassAllocator64`, the sanitizer primary allocator for large 64-bit virtual address spaces. It reserves one large space, partitions it into one region per rounded size class, maps user, metadata, and free-array memory on demand, and can release fully free pages back to the OS.

## Important APIs/Data Structures

`SizeClassAllocator64FlagMasks` currently controls random chunk shuffling. `MemoryMapper<Allocator>` adapts page-release and packed-counter storage to a specific allocator. `SizeClassAllocator64<Params>` exposes allocation-batch APIs (`GetFromAllocator`, `ReturnToAllocator`), pointer classification, metadata lookup, stats printing, forced locking, chunk iteration, and release-to-OS controls. `RegionInfo` tracks per-class mutex, free array mapping, allocated/mapped user and metadata bytes, random state, exhaustion, allocation counters, and release history. `PackedCounterArray` and `FreePagesRangeTracker` support page-release analysis.

## Control Flow

`Init` reserves or adopts the allocator space, maps region metadata, and sets the release interval. Allocation from the primary calls `GetFromAllocator`, which locks the region, remaps released Windows memory if needed, populates the free array when too few chunks are available, then returns compact pointers. `PopulateFreeArray` maps user and metadata space, ensures free-array storage, writes newly available chunks as compact offsets, optionally shuffles them, and advances region counters after all mapping succeeds. Returning chunks appends compact pointers to the free array and calls `MaybeReleaseToOS`. Release-to-OS counts which pages are fully covered by free chunks and releases contiguous ranges through `MemoryMapper`.

## Dependencies

The allocator depends on `ReservedAddressRange`, mmap/mprotect helpers, `InternalMmapVector`, sanitizer math helpers, mutexes, atomics, stats, random shuffle, memory profiling, and callbacks supplied through `Params`.

## Integration Points

It is the primary allocator for many 64-bit sanitizer combined allocators. `SizeClassAllocator64LocalCache` exchanges compact chunks with it. Combined allocator metadata, allocator purge hooks, stats printing, RSS memory profiling, and sanitizer-specific map/unmap callbacks all attach here.

## Risks

This code is tightly coupled to address-space layout and assumes `kRegionSize` can represent compact pointers with `kCompactPtrScale`. Incorrect release accounting can discard pages still containing live chunks. Mapping order deliberately advances allocation counters only after successful mapping; changing that order risks inconsistent regions. Premapped-heap mode bypasses normal mapping behavior and has separate invariants.

## Test/Build Signals

Signals include 64-bit allocator unit tests, sanitizer stress tests with purge/release-to-OS enabled, metadata-enabled sanitizer builds, Windows purge behavior, RSS profile/stat output tests, and configurations with fixed and dynamically chosen `kSpaceBeg`.
