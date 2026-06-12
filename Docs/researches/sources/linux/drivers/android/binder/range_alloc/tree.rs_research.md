# Research: sources/linux/drivers/android/binder/range_alloc/tree.rs

## Purpose
This file implements the scalable Binder mmap range allocator used once buffer fragmentation or buffer count grows beyond the small-vector threshold. It stores both allocated and free ranges in RB trees, enabling best-fit allocation and free-range merging.

## Important APIs/Data Structures
- `TreeRangeAllocator<T>`: owns `tree` keyed by offset and `free_tree` keyed by `(size, offset)`, plus total size and async-space accounting.
- `Descriptor<T>`: per-range record storing `offset`, `size`, and optional `(DescriptorState<T>, FreeNodeRes)`; `None` means free.
- `ReserveNewTreeAlloc<T>`: preallocated node reservations needed for splitting a free range during insertion.
- `FromArrayAllocs<T>`: bulk reservations used to convert from the array allocator.
- `FreeKey = (usize, usize)`: lets `free_tree` find the smallest free range satisfying a size request.

## Control Flow
`from_array` converts sorted allocated ranges into the tree representation by creating explicit descriptors for both allocated ranges and the free gaps between them, while also seeding `free_tree`. `reserve_new` finds the best-fit free descriptor via `find_best_match`, marks the chosen prefix as reserved, optionally splits the remainder into a new free descriptor, updates oneway accounting, and runs the same low-space spam heuristic used by the array allocator.

`reservation_abort` turns a reserved descriptor back into free space, restores async quota, computes the newly freed page span, and then merges adjacent free descriptors on both sides while updating `free_tree`. `reservation_commit` and `reserve_existing` switch a descriptor between reserved and allocated states while preserving the stored free-tree reservation object. `take_for_each` iterates allocated descriptors during shutdown without reconstructing a separate structure.

## Dependencies
- Uses `DescriptorState`, `FreedRange`, and `Range` from `range_alloc/mod.rs`.
- Consumed through `RangeAllocator<T>`.
- Uses `RBTree`, cursors, and `RBTreeNodeReservation` from the kernel Rust support.

## Integration Points
- Activated by `RangeAllocator` once the array allocator reaches `TREE_THRESHOLD`.
- Supplies free-page information and oneway spam detection results back to `Process`.
- Contributes allocator state to Binder debug dumps.

## Risks
- Free-range merging and split logic must keep `tree` and `free_tree` consistent; divergence would cause overlapping allocations or lost space.
- `Descriptor.state` combines allocator payload with a reserved node for the free tree, which is memory-efficient but easy to misuse if state transitions are changed later.
- Logging of `ENOSPC`, `EINVAL`, and `ENOENT` cases indicates the code expects rare internal inconsistencies or misuse and treats them as diagnostically important.

## Test/Build Signals
- Build signals include successful promotion from array allocator and use of RB-tree reservations.
- Strong runtime tests are best-fit allocation after fragmentation, neighbor-merge behavior on abort, and preservation of async quota and payload through reserve/commit/reuse cycles.
