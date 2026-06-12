# Research: sources/linux/fs/btrfs/tests/chunk-allocation-tests.c

## Purpose
This file tests chunk allocator pending-extent internals, specifically hole search and first-pending-extent lookup over a device allocation-state extent tree.

## Important APIs/data structures
The file defines `struct pending_extent_test_case` for `btrfs_find_hole_in_pending_extents()` scenarios and `struct first_pending_test_case` for `btrfs_first_pending_extent()` scenarios. The public test entry point is `btrfs_test_chunk_allocation(u32 sectorsize, u32 nodesize)`.

## Control flow
Each test allocates a dummy fs info and dummy device, marks selected ranges in `device->alloc_state` with `CHUNK_ALLOCATED`, locks `fs_info->chunk_mutex`, invokes the production helper, compares returned booleans and ranges against the vector, then clears the allocation-state tree before the next case. `btrfs_test_chunk_allocation()` runs first-pending tests before hole-search tests.

## Dependencies
The tests depend on dummy fs/device helpers from `btrfs-tests.c`, Btrfs volume/chunk allocation helpers, disk-io initialization, extent I/O tree bit operations, and kernel size constants. They test production logic without mounting a real filesystem.

## Integration points
These tests cover helper behavior used by chunk allocation to avoid racing or overlapping pending chunk allocations. They integrate with the common selftest runner through `btrfs_test_chunk_allocation()`.

## Risks
Coverage is vector-based and limited to up to two pending extents per hole-search case and one pending extent per first-pending case. The tests assume pending allocations are represented by `CHUNK_ALLOCATED` bits in the dummy device tree and that taking `chunk_mutex` mirrors production expectations.

## Test/build signals
Success is zero return from `btrfs_test_chunk_allocation()`. Failures print the named vector and mismatched expected ranges. Allocation failures return `-ENOMEM` or propagated error pointers. The file is built only with Btrfs sanity tests enabled.
