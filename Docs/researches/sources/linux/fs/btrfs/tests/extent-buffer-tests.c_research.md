# Research: sources/linux/fs/btrfs/tests/extent-buffer-tests.c

## Purpose
This file tests extent-buffer item manipulation, specifically `btrfs_split_item()` on a single dummy leaf.

## Important APIs/data structures
The test entry point is `btrfs_test_extent_buffer_operations(u32 sectorsize, u32 nodesize)`, which delegates to `test_btrfs_split_item()`. The test uses `struct btrfs_path`, `struct extent_buffer`, `struct btrfs_key`, and item accessor helpers such as `btrfs_setup_item_for_insert()`, `btrfs_item_key_to_cpu()`, `btrfs_item_size()`, `btrfs_item_ptr_offset()`, `write_extent_buffer()`, and `read_extent_buffer()`.

## Control flow
The test allocates dummy fs info, root, path, and extent buffer, inserts one csum-key item containing a string, splits it at offset 17, and verifies the two resulting keys, sizes, and payloads. It then splits the first item again at offset 4 to force item memmove behavior and verifies all three resulting slots and data fragments.

## Dependencies
The file depends on common dummy allocation helpers, Btrfs ctree item manipulation, extent I/O buffer read/write helpers, disk-io dummy extent-buffer allocation, and accessor routines.

## Integration points
This selftest guards leaf item splitting used by Btrfs tree modifications. It integrates with the global sanity runner through `btrfs_test_extent_buffer_operations()`.

## Risks
The test uses a NULL transaction handle because it operates on a single dummy level-0 leaf with enough room; this is valid for the targeted helper path but does not test leaf splitting, balancing, or transaction updates. String-based payload checks catch memmove and size regressions but do not cover all item types.

## Test/build signals
Success is zero return from `btrfs_test_extent_buffer_operations()`. Failures indicate invalid keys, lengths, or payload contents after split operations. Allocation failures return the appropriate negative errno and log through `test_std_err()`.
