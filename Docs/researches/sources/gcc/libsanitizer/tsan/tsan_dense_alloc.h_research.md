# Research: sources/gcc/libsanitizer/tsan/tsan_dense_alloc.h

## Purpose
Implements a fixed-size object allocator that returns compact `u32` indices instead of raw pointers, plus a thread-local cache for fast allocation and free.

## Important APIs/Data Structures
- `DenseSlabAllocCache`: per-thread cache of free indices.
- `template <typename T, uptr kL1Size, uptr kL2Size, u64 kReserved> class DenseSlabAlloc`.
- Public methods: `Alloc`, `Free`, `Map`, `FlushCache`, `InitCache`, `AllocatedMemory`, `ForEach`.
- Internal state: `map_`, `freelist_`, `fillpos_`, `Block`, `Refill`, `Drain`, `AllocSuperBlock`.

## Control Flow
Fast-path allocation pops an index from the thread-local cache; if empty, `Refill` tries to atomically pop a batch from the global freelist and otherwise falls back to `AllocSuperBlock`, which mmaps a new slab, placement-news each object, and seeds the cache. Freeing pushes into the cache and drains half the cache to the global freelist when full. `Map` translates a compact index back into the object address.

## Dependencies
Depends on sanitizer common allocation/mapping helpers, TSan definitions, atomics, and mutexes for slow-path slab growth.

## Integration Points
Useful for TSan data structures where pointer-size overhead matters and objects are stable in mmapped slabs. The index-based design also leaves high bits available for reserved tagging.

## Risks
The allocator assumes `sizeof(T) > sizeof(IndexT)` and that `T` can be placement-new constructed into raw mapped memory. ABA handling is only partially mitigated by the 32-bit counter embedded in `freelist_`, so changing stack semantics would need care. Exhausting `kL1Size * kL2Size` is fatal.

## Test/Build Signals
Header-only behavior is validated through TSan subsystems that instantiate dense allocators. Correct growth, mapping, and reuse are indirectly covered by runtime stress tests on metadata-heavy workloads.
