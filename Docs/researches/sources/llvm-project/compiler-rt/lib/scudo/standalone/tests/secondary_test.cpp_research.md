# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/tests/secondary_test.cpp

## Purpose
This file tests Scudo's secondary map allocator and cache directly, including cached and uncached configurations, guard-page accounting, alignment/size combinations, iteration, release races, cache retrieval order, fragmentation heuristics, cache eviction, options, and age-based release.

## Important APIs/Data Structures
Local configs are `TestNoCacheConfig`, `TestNoCacheNoGuardPageConfig`, `TestCacheConfig`, and `TestCacheNoGuardPageConfig`. `AllocatorInfoType<Config>` owns `scudo::MapAllocator<scudo::SecondaryConfig<Config>>`, `GlobalStats`, and `Options`. `CacheInfoType` directly tests `scudo::MapAllocatorCache`, `scudo::CachedBlock`, `MemMapT`, and custom unmap callback behavior. APIs include `allocate`, `deallocate`, `getBlockSize`, `canCache`, `iterateOverBlocks`, `disable`, `enable`, `getGuardPageSize`, `setOption`, `retrieve`, `store`, and `releaseOlderThanTestOnly`.

## Control Flow
Basic tests allocate, write, deallocate, and optionally death-test use-after-unmap when cache is unavailable. Combination tests sweep sizes and alignments mimicking combined allocator size calculations. Iteration tests collect active allocations while disabled. Race tests run concurrent allocate/deallocate loops while release interval is zero. Guard-page tests compare mapped stats between guarded and unguarded configs. Cache tests manufacture `MemMapT` entries, store them, retrieve in expected order, test partial-chunk fragmented-page thresholds, force eviction, change cache options, and release entries by timestamps.

## Dependencies
The file includes `allocator_config.h`, `allocator_config_wrapper.h`, `secondary.h`, `memtag.h`, and the unit test shim. It uses C++ threading, mutexes, condition variables, vectors, randomization, and page-size helpers.

## Integration Points
The secondary allocator serves large allocations and alignment-heavy allocations in the combined allocator. Cache option tests align with mallopt/runtime options, and guard-page behavior feeds allocator overflow protection expectations.

## Risks
There is a duplicated `std::unique_lock<std::mutex> Lock(Mutex);` in the release-race lambda as read from the source, which is a compile-time redeclaration risk unless hidden by source evolution or macro context. Age-based cache tests depend on `getMonotonicTimeFast` advancing and spin until it does. Death tests around unmapped memory are sensitive to address reuse.

## Test/Build Signals
Passing tests confirm secondary allocation, guard pages, cache policy, iteration, release races, option handling, and timestamp-based release. Build failures in this file are high-signal because the direct secondary API is template-heavy and config-sensitive.
