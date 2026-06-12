# Research: sources/linux/fs/minix/bitmap.c

## Purpose
`bitmap.c` manages MINIX block and inode allocation bitmaps and provides raw on-disk inode lookup helpers. It is responsible for counting free resources, allocating/freeing blocks and inodes, and clearing deleted inode metadata on disk.

## Important APIs and Data Structures
Important functions are `minix_free_block()`, `minix_new_block()`, `minix_count_free_blocks()`, `minix_V1_raw_inode()`, `minix_V2_raw_inode()`, `minix_free_inode()`, `minix_new_inode()`, and `minix_count_free_inodes()`. Internal helpers include `count_free()` and `minix_clear_inode()`.

The core state comes from `struct minix_sb_info`: `s_imap`, `s_zmap`, bitmap block counts, `s_firstdatazone`, `s_nzones`, `s_ninodes`, and zone-size shift. Bitmap mutation is protected by the file-local `bitmap_lock`.

## Control Flow
Freeing a block validates that the block lies in the data zone, maps it to a zone bitmap index and bit number, clears that bit under `bitmap_lock`, warns if already clear, and marks the bitmap buffer dirty. Allocation scans zone map buffers for the first zero bit, sets it, marks the buffer dirty, converts the bit index back to an on-disk zone number, and returns zero on failure.

Inode allocation scans inode maps similarly, allocates a VFS inode with `new_inode()`, sets the bitmap bit, validates the inode number, initializes owner/timestamps/MINIX private tree state, inserts the inode into the hash, and marks it dirty. Freeing an inode validates range, clears the on-disk raw inode mode/link count, clears the inode bitmap bit, and dirties the bitmap buffer.

## Dependencies
This file depends on `minix.h`, buffer heads (`sb_bread()`, `mark_buffer_dirty()`, `brelse()`), bit operations, VFS inode allocation, and MINIX endian-aware bit helpers such as `minix_find_first_zero_bit()`, `minix_set_bit()`, and `minix_test_and_clear_bit()`.

## Integration Points
Name/inode operations call `minix_new_inode()` and `minix_free_inode()` for create/unlink flows. Block mapping code calls `minix_new_block()` and `minix_free_block()`. Superblock/statfs paths call the count functions. Raw inode helpers are used by inode read/write logic to locate V1/V2 on-disk inode structures.

## Risks
Bitmap indexing is sensitive to block size and reserved inode zero handling. `minix_new_block()` sets a bit before validating the final zone and breaks on out-of-range without clearing it, relying on valid bitmap geometry. Free paths only print warnings on double free rather than failing hard. The global spinlock serializes all MINIX bitmap changes, which is simple but coarse.

## Test and Build Signals
Build signals include available MINIX bit helpers and buffer-head APIs. Runtime tests should create and delete files until inode exhaustion, allocate/free file blocks, run statfs free counts, mount V1 and V2/V3 images, verify deleted raw inodes have cleared mode/link count, and check corruption paths for out-of-range inode or zone warnings.
