# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_allocator_primary64.h

## Purpose
This header implements the 64-bit primary size-class allocator for sanitizer runtimes. It reserves a large address-space range, partitions it into one region per size class, uses compact free-array entries for freed chunks, and can return fully free pages to the OS over time.

## Important APIs/data structures
- `MemoryMapper<Allocator>` tracks released-page statistics and supplies temporary buffers for packed counters.
- `SizeClassAllocator64<Params>` is the main allocator template.
- `CompactPtrT` stores per-region chunk offsets compactly.
- `RegionInfo` records mutexes, mapped/allocated user and metadata bytes, free-array usage, stats, and release-to-OS state.
- `PackedCounterArray` and `FreePagesRangeTracker` support page-release analysis.

## Control flow
`Init()` reserves allocator space, maps region-info storage, and configures the release interval. `GetFromAllocator()` ensures enough mapped user/meta/free-array space exists, populates newly available chunks into the free array, and hands compact pointers back to the local cache. `ReturnToAllocator()` appends freed compact pointers and calls `MaybeReleaseToOS()`, which counts fully free pages and releases them through `ReleaseFreeMemoryToOS` when thresholds and timing allow.

## Dependencies
This file must be included from `sanitizer_allocator.h` and depends on address-range reservation, mapping helpers, atomics, allocator stats, memory profiling, and the matching 64-bit local-cache template.

## Integration points
Most 64-bit sanitizer allocators use this as their primary backend, and `CombinedAllocator` layers a secondary allocator and local caches on top of it. The release-to-OS hooks also make it important for memory-footprint reporting and purge behavior.

## Risks
The design assumes a large, appropriately aligned virtual address range is available; if not, initialization fails or reports severe warnings. Release-to-OS heuristics are complex and platform-sensitive, Windows has a special remap path, and compact-pointer arithmetic depends on region and scale invariants staying exact. Region exhaustion and metadata/free-array overlap checks are also critical correctness boundaries.

## Test/build signals
This is header-only template code, but it exposes many observable behaviors: `ReleaseToOSIntervalMs`, `ForceReleaseToOS`, detailed `PrintStats()` output, and memory-profile filling. Good allocator tests should cover region growth, aligned allocations, chunk iteration, and page-release behavior across several chunk-size/page-size relationships.
