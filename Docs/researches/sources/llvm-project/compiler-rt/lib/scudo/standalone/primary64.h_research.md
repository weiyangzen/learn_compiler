# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/primary64.h

## Purpose
`primary64.h` implements Scudo's 64-bit primary size-class allocator. It reserves or lazily creates one address-space region per size class, maps user pages on demand, manages compact-pointer freelists, feeds per-thread caches, and returns unused physical pages to the operating system without unmapping the virtual reservation.

## Important APIs and Data Structures
The main template is `SizeClassAllocator64<Config>`, parameterized by compact pointer type, size-class map, condition variable type, region sizing, group sizing, block-cache enablement, and mapping policy. Public APIs include `init`, `popBlocks`, `pushBlocks`, `disable`, `enable`, `iterateOverBlocks`, stats and fragmentation printers, option handling, and release methods. Core internal state is `RegionInfoArray[NumClasses]`; each `RegionInfo` owns a freelist lock, memory-map lock, optional condition variable, region base, random state, `BlocksInfo`, `PagesInfo`, `ReleaseToOsInfo`, exhaustion state, and population state.

Free memory is organized as sorted `BatchGroupT` lists keyed by compact group base, each with `BatchT` transfer batches. Batch-class blocks are special because batches and batch groups are allocated from the batch class itself.

## Control Flow
Initialization seeds per-region randomness, reserves contiguous regions when configured, initializes each region, binds condition variables, and applies the release interval option. Allocation cache refills call `popBlocks`; it first attempts to pop from the freelist, then serializes population through either locks or condition variables, maps more pages if needed, shuffles new blocks by group, pushes them into the freelist, and pops blocks for the caller. Deallocation cache drains call `pushBlocks`; non-batch classes are sorted by memory group and inserted into existing or new batch groups, while batch-class blocks are stored in self-contained batches.

Page release flows through `tryReleaseToOS` or `releaseToOS`, then `releaseToOSMaybe`. The allocator checks thresholds and timing, extracts candidate groups, marks free blocks into a `PageReleaseContext`, calls `releaseFreeMemoryToOS`, updates adaptive thresholds, and merges groups back.

## Dependencies
This file depends on Scudo allocator primitives: common definitions, bytemap, condition variables, intrusive lists, memory maps, memory tagging, options, release helpers, local/no-cache size-class adapters, stats, string formatting, thread annotations, and tracing.

## Integration Points
`SizeClassAllocatorLocalCache` and `SizeClassAllocatorNoCache` call `popBlocks`, `pushBlocks`, `compactPtr`, `decompactPtr`, and `getBatchClassBlock`. The combined allocator uses stats, release, block iteration, and nearest-block discovery. `release.h` supplies `PageReleaseContext`, recorders, and `releaseFreeMemoryToOS`. `report.cpp` supplies fatal paths such as batch-class exhaustion.

## Risks
Correctness relies on lock ordering: memory-map lock before freelist lock, and batch class locked last during global disable. Batch-class freelist invariants are subtle because metadata blocks are themselves free-list entries. Page release temporarily removes groups from the active freelist, so merge-back correctness and condition-variable notifications are critical. `findNearestBlock` explicitly reads region allocation metadata without locking, which is acceptable for diagnostics but risky for precise concurrent reasoning.

## Test and Build Signals
The file is a header-only template compiled through Scudo runtime objects and unit tests. Relevant signals include primary allocator tests, release tests, stats tests, size-class map tests, and thread-safety builds enabled by `-Werror=thread-safety` in the Scudo test CMake. Debug builds exercise many `DCHECK` and `CHECK` invariants.
