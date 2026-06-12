# Research: sources/linux/fs/udf/balloc.c

## Purpose
`balloc.c` implements UDF block allocation and freeing. It supports both allocation bitmaps and unallocated-space tables, updates logical volume integrity free-space counters, handles preallocation, and exports the block allocator APIs used by inode and directory growth paths.

## Important APIs/Data Structures
- Public APIs: `udf_free_blocks`, `udf_prealloc_blocks`, and `udf_new_block`.
- Bitmap helpers: `read_block_bitmap`, `load_block_bitmap`, `udf_bitmap_free_blocks`, `udf_bitmap_prealloc_blocks`, and `udf_bitmap_new_block`.
- Table helpers: `udf_table_free_blocks`, `udf_table_prealloc_blocks`, and `udf_table_new_block`.
- Data structures used: `struct udf_bitmap`, `struct udf_part_map`, `struct udf_sb_info`, `struct kernel_lb_addr`, `struct logicalVolIntegrityDesc`, `struct unallocSpaceEntry`, and extent-position helpers from inode code.
- Locking: `s_alloc_mutex` serializes allocator mutations.

## Control Flow
`udf_new_block` dispatches based on partition flags to bitmap or table allocation. Bitmap allocation normalizes the goal, loads a bitmap group, scans for a free bit, searches nearby/backward for locality, clears the bit, marks the bitmap dirty, decrements free space, and returns the logical block. Table allocation scans unallocated extents for the extent closest to the goal, consumes the beginning of that extent, rewrites or deletes the extent descriptor, decrements free space, and returns the block.

`udf_free_blocks` validates range arithmetic, dispatches to bitmap or table freeing, and subtracts bytes from the owning inode. Bitmap freeing sets bits across bitmap group boundaries and updates free-space accounting. Table freeing attempts to merge with adjacent unallocated extents; if no descriptor space is available it may create an indirect extent by stealing one block from the just-freed range. Preallocation mirrors allocation: bitmap preallocation clears consecutive free bits from a requested start, while table preallocation consumes matching unallocated extents.

## Dependencies
The file includes `udfdecl.h`, `udf_i.h`, `udf_sb.h`, kernel bit operations, and overflow helpers. It depends on buffer-head reads/writes, UDF block translation, extent iteration and mutation routines such as `udf_next_aext`, `udf_write_aext`, `udf_add_aext`, `udf_delete_aext`, and `udf_setup_indirect_aext`.

## Integration Points
- `inode.c` calls `udf_new_block`, `udf_prealloc_blocks`, and `udf_free_blocks` while mapping, splitting, merging, truncating, and extending extents.
- `ialloc.c` uses `udf_new_block` and `udf_free_blocks` for inode storage.
- The logical volume integrity descriptor is updated through `udf_add_free_space` and `udf_updated_lvid`.
- Partition flags choose whether allocation uses `s_uspace.s_bitmap` or `s_uspace.s_table`.

## Risks
- Block range validation is critical. Overflow or partition-length mistakes can free or allocate outside the partition.
- Bitmap consistency checks treat bits that should be reserved as corruption; false positives can make allocation fail, while false negatives can allocate reserved metadata.
- The table free path mutates extent lists while holding `s_alloc_mutex`; calling APIs that allocate new blocks under this lock is explicitly avoided.
- Free-space accounting uses signed effects through an unsigned-looking helper parameter; callers rely on two's-complement addition for decrement operations.
- Partial failures in table extent updates can leak blocks or leave fragmented/unreachable free-space descriptors.

## Test/Build Signals
- Build coverage comes from `CONFIG_UDF_FS` with `BUFFER_HEAD` and `CRC_ITU_T` selected.
- Runtime tests should exercise bitmap and table partitions, free across bitmap group boundaries, goal-directed allocation near partition end, preallocation, ENOSPC, and corrupted bitmap/table media.
- Integrity signals include correct LVID free-space counts, no inode byte-accounting drift, and successful fsck/mount after allocate/free stress.
