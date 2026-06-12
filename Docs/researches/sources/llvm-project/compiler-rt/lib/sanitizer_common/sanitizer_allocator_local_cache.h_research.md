# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_allocator_local_cache.h

## Purpose

This header implements per-thread local caches for the sanitizer primary allocators. The caches reduce allocator lock traffic by batching chunks between threads and the global size-class allocator.

## Important APIs/Data Structures

`SizeClassAllocator64LocalCache<SizeClassAllocator>` stores compact pointers in `PerClass` arrays sized by `SizeClassMap::kMaxNumCachedHint`. It exposes `Init`, `Destroy`, `Allocate`, `Deallocate`, and `Drain`. `SizeClassAllocator32LocalCache<SizeClassAllocator>` stores direct pointers, manages `TransferBatch` objects, and adds `CreateBatch`/`DestroyBatch` for batch allocation policy.

## Control Flow

On allocation, the cache checks the per-class count and calls `Refill` if empty. The 64-bit cache asks the allocator for compact chunks via `GetFromAllocator`; the 32-bit cache obtains a `TransferBatch`, copies it into the local array, and destroys or returns the batch holder. On deallocation, both caches lazily initialize per-class limits, append the freed chunk, update stats, and drain half a full cache back to the allocator when reaching `max_count`. `Destroy` drains all classes before unregistering stats.

## Dependencies

This file must be included from `sanitizer_allocator.h`, relying on allocator templates, `AllocatorStats`, `AllocatorGlobalStats`, `TransferBatch`, `MemoryMapper`, sanitizer checks, and reporting helpers.

## Integration Points

These cache types are exported as `AllocatorCache` from primary allocator templates and used by `CombinedAllocator` and thread-local sanitizer allocator state. They also feed allocator global statistics through `AllocatorStats`.

## Risks

Cache initialization is lazy and must handle deallocation as a thread's first allocator operation. Batch allocation failure while draining in the 32-bit cache is fatal. Incorrect `max_count`, `class_size`, or batch-class selection would corrupt allocator accounting or free-list contents.

## Test/Build Signals

Relevant signals are allocator unit tests, sanitizer stress tests with many threads, tests that destroy thread caches, statistics-query tests, and builds with both `SizeClassAllocator32` and `SizeClassAllocator64` configurations.
