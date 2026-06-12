# Research: sources/gcc/libsanitizer/lsan/lsan_allocator.cpp

## Purpose
This file implements the standalone LeakSanitizer allocator layer and the metadata/query hooks that leak scanning uses to understand heap chunks.

## Important APIs/data structures
- Global allocator state: a static `Allocator allocator` plus `max_malloc_size`.
- Allocation lifecycle functions: `InitializeAllocator`, `Allocate`, `Deallocate`, `Reallocate`, `Calloc`, and the `lsan_*` malloc-family wrappers.
- Metadata helpers: `Metadata`, `RegisterAllocation`, `RegisterDeallocation`, `GetMallocUsableSize`, `GetMallocBegin`, and `PointsIntoChunk`.
- Leak-scanning integration: `LockAllocator`, `UnlockAllocator`, `GetAllocatorGlobalRange`, `GetAllocatorCacheRange`, `ForEachChunk`, `IgnoreObject`, and `LsanMetadata` accessors.
- Public sanitizer query APIs: `__sanitizer_get_current_allocated_bytes`, `__sanitizer_get_heap_size`, ownership and size queries, and `__sanitizer_purge_allocator`.

## Control flow
Initialization first configures allocator behavior and caps maximum allocation size. Each successful allocation records metadata, stack traces, and hooks, then marks the chunk allocated with an atomic store. Deallocation clears metadata and runs free hooks before returning memory. Reallocation temporarily unregisters the old chunk, delegates to the allocator, and re-registers either the new chunk or the old one if reallocation fails. Leak-scanning paths lock or iterate the allocator, translate interior pointers back to chunk bases, and expose metadata through `LsanMetadata`.

## Dependencies
It depends on `lsan_allocator.h`, `lsan_common.h`, multiple sanitizer allocator interfaces/checks/reporting headers, stack depot support, errno helpers, and common runtime flags.

## Integration points
This file is the heap core beneath standalone LSan. `lsan.cpp` initializes it, interceptor code routes malloc-family calls into its `lsan_*` wrappers, and leak-scanning logic uses `ForEachChunk`, `PointsIntoChunk`, and `LsanMetadata` to classify reachable versus leaked allocations.

## Risks
Allocator metadata correctness is critical. Mistakes in registration, deallocation ordering, or pointer-to-chunk translation would directly corrupt leak reports. The file also deliberately clears primary-allocator memory itself instead of relying on allocator internals, so changes to allocator behavior can affect performance assumptions.

## Test/build signals
This source exposes many public sanitizer query interfaces and several scanning hooks, which are strong signs it is meant to support both runtime functionality and tests. The explicit overflow, alignment, OOM, and RSS-limit reporting paths also indicate broad defensive coverage.
