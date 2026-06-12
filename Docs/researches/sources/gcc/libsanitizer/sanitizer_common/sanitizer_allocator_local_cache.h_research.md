# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_allocator_local_cache.h

## Purpose
This header implements the thread-local cache layers used by the primary allocator variants. It provides fast per-thread allocation/deallocation paths for both 64-bit and 32-bit size-class allocators to reduce global lock traffic.

## Important APIs/data structures
- `SizeClassAllocator64LocalCache<Allocator>` with per-class compact-pointer arrays and `MemoryMapper`-assisted draining.
- `SizeClassAllocator32LocalCache<Allocator>` with per-class pointer arrays and `TransferBatch` management.
- Shared lifecycle methods: `Init`, `Destroy`, `Allocate`, `Deallocate`, and `Drain`.
- Per-class state tracks `count`, `max_count`, `class_size`, and batch-class metadata.

## Control flow
On allocation, each cache tries to pop a cached chunk and refills from the primary allocator when empty. On deallocation, it pushes into the cache and drains back to the primary allocator when full. The 32-bit variant may allocate or reuse `TransferBatch` objects to pass groups of free chunks back to the allocator efficiently.

## Dependencies
This file must be included from `sanitizer_allocator.h` and depends on the primary allocator APIs, allocator statistics, `MemoryMapper`, and `TransferBatch` behavior provided by the primary allocator templates.

## Integration points
`CombinedAllocator` calls `InitCache`, `DestroyCache`, and cache allocation/deallocation methods through these templates. Concrete primary allocators from `sanitizer_allocator_primary32.h` and `sanitizer_allocator_primary64.h` supply the class maps and transfer semantics.

## Risks
Cache initialization is lazy and must handle “first operation is deallocation” correctly, which is why `InitCache` is called from deallocation paths. Failure to allocate a transfer batch while draining is treated as fatal, so cache-release paths are not fully failure-tolerant. Tuning relies heavily on class-map hints, so bad size-class metadata can hurt performance or memory usage.

## Test/build signals
This is header-only template code. A good test matrix includes refill, drain, cold deallocation, batch allocation paths, and stats registration/unregistration for both 32-bit and 64-bit cache variants.
