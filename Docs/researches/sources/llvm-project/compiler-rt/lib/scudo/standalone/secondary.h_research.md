# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/secondary.h

## Purpose
`secondary.h` implements Scudo's mmap-backed secondary allocator for large allocations. It surrounds allocations with optional guard pages, stores large-block headers adjacent to user data, supports memory tagging, and optionally caches freed mappings.

## Important APIs and Data Structures
`LargeBlock::Header` records intrusive-list links, commit base and size, and the owning `MemMapT`. `CachedBlock` stores cache metadata, LRU links, timestamps, and no-access state. `MapAllocatorNoCache` is a disabled cache adapter. `MapAllocatorCache<Config>` manages fixed cache entries, optional quarantine, LRU and available lists, release intervals, cache size limits, retrieval stats, memory-tag permission transitions, and release-to-OS operations. `MapAllocator<Config>` exposes `init`, `allocate`, `deallocate`, `tryAllocateFromCache`, block introspection, iteration, options, stats, memory tagging disablement, and test unmapping.

## Control Flow
`allocate` adds optional slack, normalizes alignment, tries the cache for sub-page alignment, otherwise reserves a mapping with optional guard pages, trims 32-bit large-alignment waste, commits the usable range via `mapSecondary`, writes the large-block header, updates in-use lists and stats, and returns the user pointer. `deallocate` removes the header from `InUseBlocks`; cacheable mappings are stored in `MapAllocatorCache`, otherwise their `MemMapT` is copied out and unmapped. Cache retrieval scans LRU entries for an acceptable fit, removes the best entry, optionally releases fragmented pages, restores permissions, retags metadata, and returns the block.

## Dependencies
The file depends on chunk metadata, common helpers, intrusive lists, memory maps, memory tagging, mutexes, options, stats, strings, thread annotations, tracing, and vectors.

## Integration Points
The combined allocator delegates large allocations to `MapAllocator`. Cache options are controlled through Scudo option plumbing. Stats integrate with `GlobalStats` through `LocalStats`. Memory tagging behavior depends on allocator configuration and runtime options.

## Risks
Alignment, guard-page, and header placement arithmetic is security-sensitive. Cached mappings may have pages released or permissions set to no-access, so retrieval must restore permissions and tags exactly. The cache has concurrent LRU/quarantine state guarded by one mutex; unmapping is deliberately done outside the lock for evictions.

## Test and Build Signals
Secondary allocator tests, map tests, memtag tests, and stats tests cover this file. CMake links Scudo unit tests against runtime objects that instantiate the secondary allocator and optional GWP-ASan objects when configured.
