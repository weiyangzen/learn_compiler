# Research: sources/linux/fs/ext2/ialloc.c

## Purpose
This file implements ext2 inode allocation and freeing. It reads inode bitmaps, selects block groups for new inodes, updates inode/group/global counters, initializes new inode metadata, handles quotas/ACLs/security labels, and counts free inodes/directories.

## Important APIs/Data Structures
- `ext2_new_inode()` allocates and initializes a new inode in a chosen block group.
- `ext2_free_inode()` clears an inode bitmap bit and updates counters after inode eviction.
- `find_group_dir()`, `find_group_orlov()`, and `find_group_other()` implement placement policies for directories and non-directories.
- `read_inode_bitmap()` loads a group's inode bitmap.
- `ext2_count_free_inodes()` and `ext2_count_dirs()` aggregate descriptor counters.
- `s_debts`, `s_freeinodes_counter`, and `s_dirs_counter` in `ext2_sb_info` guide Orlov allocation and global accounting.

## Control Flow
Freeing an inode first releases quota, validates the inode number, computes its block group and bitmap bit, reads the bitmap, clears the bit atomically under the block-group lock, updates free inode and directory counts, marks the bitmap dirty, and syncs if required.

New inode allocation starts with `new_inode()`, chooses a target group based on file type and mount options, then scans groups and inode bitmap zero bits until it atomically claims one. After claiming, it updates descriptor and percpu counters, initializes ownership, inode number, timestamps, block pointers, ext2 flags, generation, block group, and state. It inserts the inode locked, initializes quotas, allocates quota, initializes inherited ACLs and security xattrs, marks the inode dirty, prereads the on-disk inode block, and returns the locked new inode. Failures after insertion drop quota, clear link count, and discard the new inode.

## Dependencies
The file depends on quota operations, backing-device and buffer-head I/O, randomness for Orlov directory spreading, `ext2.h`, `xattr.h`, and `acl.h`. It uses `ext2_get_group_desc()`, `ext2_count_free_inodes()`, `ext2_count_free_blocks()`, `ext2_init_acl()`, and `ext2_init_security()`.

## Integration Points
- `namei.c` calls `ext2_new_inode()` for create, tmpfile, mknod, symlink, and mkdir.
- `inode.c` calls `ext2_free_inode()` during eviction of deleted inodes.
- Allocation policy coordinates with block allocation by trying to place inodes near parents and considering free blocks in groups.
- ACL/security initialization connects newly allocated inodes to optional xattr-backed metadata.

## Risks
- Bitmap/group descriptor races are handled with atomic bit operations and group locks; stale approximate counters can still force retries and full scans.
- Failure paths after claiming an inode must release quota and discard new inode state correctly or leak allocated inode bits until cleanup.
- Orlov allocator thresholds depend on approximate counters and debt tracking; edge cases on small filesystems need fallback handling.
- Reserved/nonexistent inode validation prevents allocation or freeing outside the legal inode range.
- `insert_inode_locked()` failure indicates duplicate inode number and is treated as filesystem error.

## Test/Build Signals
- Tests should cover directory and file placement, old allocator vs Orlov allocator, full bitmap retry, quota failures, ACL/security initialization failures, and freeing directories vs files.
- Small-filesystem tests should exercise Orlov fallback when averages are zero or approximate counters are stale.
- Synchronous mount tests should confirm inode bitmap sync behavior.
- Debug builds can compare descriptor free-inode counts against bitmap recounts.
