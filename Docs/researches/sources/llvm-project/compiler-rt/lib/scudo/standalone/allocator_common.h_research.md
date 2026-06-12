# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/allocator_common.h

## Purpose
This header defines shared Scudo allocator batching data structures used by size-class allocators and local caches.

## Important APIs/Data Structures
`Batch<SizeClassAllocator>` stores a variable-length array of compact block pointers with a `Count` and `Next` link. It exposes `setFromArray`, `appendFromArray`, `appendFromBatch`, `clear`, `empty`, `add`, `moveToArray`, `moveNToArray`, `getCount`, `isEmpty`, and `get`. `BatchGroup<SizeClassAllocator>` groups batches by compact pointer group base and tracks release-to-OS checkpoint bytes and max cached entries.

## Control Flow
Batch methods copy compact pointers between arrays and batches while maintaining count bounds with `DCHECK`s. `appendFromBatch` drains from the back of another batch; move methods transfer data out and shrink or clear the batch.

## Dependencies
It depends on Scudo `common.h` for types/checks/memcpy and `list.h` for `SinglyLinkedList`.

## Integration Points
Primary allocator caches and transfer batch logic use these structures to pass groups of free blocks efficiently between central and local caches.

## Risks
`Batch` uses a flexible trailing array, so allocation size must include storage for `Blocks`. Count arithmetic is manually cast to `u16`, making bounds checks important.

## Test/Build Signals
Compilation with allocator users plus batch/cache unit tests are the main signals that compact pointer movement and batch grouping remain valid.
