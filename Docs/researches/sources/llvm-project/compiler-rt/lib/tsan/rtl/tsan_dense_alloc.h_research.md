# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_dense_alloc.h

## Purpose
Provides a dense fixed-size-object slab allocator that returns compact 32-bit indexes instead of direct pointers.

## Important APIs/Data Structures
Important types are `DenseSlabAllocCache` and `DenseSlabAlloc<T, kL1Size, kL2Size, kReserved>` with `Alloc`, `Free`, `Map`, cache init/flush, memory accounting, and iteration.

## Control Flow
Per-thread caches hold indexes. Refill pops a batch from a lock-free freelist or maps a new superblock. Free drains cache batches back to the ABA-counted freelist. `Map` converts indexes to mapped object addresses.

## Dependencies
Depends on sanitizer mmap/unmap, atomics, locks, placement construction, and `tsan_defs.h`.

## Integration Points
Used by TSan internals needing many stable metadata objects with compact references.

## Risks
Capacity overflow is fatal. The freelist encodes node index and ABA counter in one 64-bit word; reserved bits and L1/L2 sizes must satisfy static constraints.

## Test/Build Signals
Build signals are template static assertions. Runtime signals include allocator growth logs, allocated-memory accounting, and correct cache flush/iteration behavior.
