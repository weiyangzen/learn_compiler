# Research: sources/linux/drivers/android/binder/range_alloc/array.rs

## Purpose
This file provides the small-allocation-count implementation of Binder's mmap range allocator. It keeps allocated ranges in a sorted vector and is optimized for the low-fragmentation, low-entry-count case before the allocator upgrades to a tree-backed representation.

## Important APIs/Data Structures
- `ArrayRangeAllocator<T>`: owns a sorted `KVec<Range<T>>`, total size, and remaining async/oneway quota.
- `FindEmptyRes`: helper describing the insertion index and offset for a new allocation.
- Main methods: `reserve_new`, `reservation_abort`, `reservation_commit`, `reserve_existing`, `take_for_each`, `debug_print`.

## Control Flow
`reserve_new` first checks whether an oneway allocation would exceed `free_oneway_space`, then linearly finds a gap with `find_empty_range`, inserts a reserved `Range`, updates async quota, and optionally reports oneway spam if the async pool is below the threshold and the current pid dominates usage.

`reservation_abort` removes a reserved range, restores oneway quota if needed, and computes a `FreedRange` covering pages that became wholly unused so the caller can mark them reclaimable. `reservation_commit` transitions a reserved range to allocated and stores the caller's `T` payload. `reserve_existing` performs the inverse transition, taking an allocated range back to reserved and returning its metadata and payload. `take_for_each` destroys the allocator view by yielding all allocated entries to a callback during shutdown.

## Dependencies
- Uses `Range`, `DescriptorState`, and `FreedRange` from `range_alloc/mod.rs`.
- Consumed only through the polymorphic `RangeAllocator<T>` wrapper.
- Uses page constants to compute freed-page coverage.

## Integration Points
- Selected automatically by `RangeAllocator` for the initial representation.
- Supplies free-page information to `Process::buffer_raw_free`, which feeds `ShrinkablePageRange::stop_using_range`.
- Oneway spam heuristics feed transaction-layer reporting through `Process::buffer_alloc`.

## Risks
- Linear scans are acceptable only while entry counts stay small; correctness is fine, but performance would degrade if the upgrade threshold were wrong.
- Freed-page calculations around partial-page neighbors are subtle and affect whether backing pages stay mapped or become reclaimable too early.
- `insert_within_capacity(...).unwrap()` assumes the caller arranged capacity correctly through the wrapper allocator.

## Test/Build Signals
- Build signal is successful use through `RangeAllocator::reserve_new`.
- Useful runtime tests are gap reuse, partial-page free calculations at both ends of a range, and oneway quota exhaustion/spam detection before tree upgrade.
