# Research: sources/linux/fs/qnx4/bitmap.c

## Purpose
`bitmap.c` provides QNX4 free-block counting for statfs.

## Important APIs/Data Structures
The exported function is `qnx4_count_free_blocks(struct super_block *sb)`. It uses the cached bitmap inode at `qnx4_sb(sb)->BitMap`, reads its first extent and size, and counts zero bits in bitmap blocks.

## Control Flow
The function computes the bitmap's starting disk block from `di_first_xtnt.xtnt_blk - 1`, then reads bitmap blocks until `di_size` bytes have been examined. For each block, it counts free bits as `bytes * BITS_PER_BYTE - memweight(bh->b_data, bytes)`, releases the buffer, and advances. I/O failure logs an error and returns the partial count accumulated so far.

## Dependencies
It depends on buffer-head reads, bit operations, QNX4 endian conversion, and the superblock-private bitmap inode discovered by `qnx4_checkroot()` in `inode.c`.

## Integration Points
`qnx4_statfs()` calls this function to fill `f_bfree` and `f_bavail`. The bitmap inode is cached during mount and freed during superblock teardown.

## Risks
If the bitmap inode is missing or corrupt, statfs can report wrong free-space values or stop early on read failure. The function trusts bitmap size from on-disk metadata and only bounds each read chunk to `QNX4_BLOCK_SIZE`.

## Test/Build Signals
Runtime signals include `statfs()` returning block counts based on the `.bitmap` file and logging `I/O error in counting free blocks` when bitmap reads fail.
