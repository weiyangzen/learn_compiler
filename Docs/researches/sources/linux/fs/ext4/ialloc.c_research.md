# Research: sources/linux/fs/ext4/ialloc.c

## Purpose
`ialloc.c` manages ext4 inode allocation, freeing, inode bitmap validation, orphan inode loading, inode-count summaries, and lazy inode-table zeroing. It is responsible for selecting placement groups, updating inode bitmaps and group descriptors, and initializing new VFS/ext4 inode state.

## Important APIs and Data Structures
Public functions include `ext4_mark_bitmap_end()`, `ext4_end_bitmap_read()`, `ext4_free_inode()`, `ext4_mark_inode_used()`, `__ext4_new_inode()`, `ext4_orphan_get()`, `ext4_count_free_inodes()`, `ext4_count_dirs()`, and `ext4_init_inode_table()`.

Internal placement helpers include `get_orlov_stats()`, `find_group_orlov()`, `find_group_other()`, `recently_deleted()`, and `find_inode_bit()`. `struct orlov_stats` summarizes free clusters, free inodes, and used directories for block groups or flex groups.

The code manipulates inode bitmap buffer heads, group descriptors, flex group counters, percpu counters, quota state, project ids, encryption contexts, ACL/security xattrs, ext4 inode flags, generation and checksum seeds, inline-data state, extent-tree initialization, and lazyinit synchronization through `grp->alloc_sem`.

## Control Flow
Inode bitmap reads use `ext4_read_inode_bitmap()`, which validates group descriptors, handles uninitialized inode bitmaps by synthesizing an empty bitmap, submits metadata reads when needed, verifies checksums, and marks corrupt groups. `ext4_free_inode()` validates reference and link counts, clears the inode before freeing its bitmap bit, updates group and flex counters, recalculates checksums, journals bitmap and descriptor metadata, and reports already-clear bits as corruption.

`__ext4_new_inode()` starts by rejecting deleted parent directories, creating a VFS inode, assigning owner, group, and project id, preparing encryption, initializing quotas, and adding xattr credit estimates if it must start its own journal handle. It chooses a target group from a caller goal, Orlov directory placement, or non-directory placement. It then searches groups for a free bit, starts a journal handle if needed, atomically sets the bit under the group lock, journals the bitmap and group descriptor, initializes block bitmap state if required, updates group counters/checksums, assigns inode number and ext4 inode fields, inserts the inode into the inode hash, initializes encryption/ACL/security xattrs, enables extents for eligible file types, marks the inode dirty, and returns it unlocked only after the caller finishes normal new-inode processing.

`ext4_mark_inode_used()` is a replay/support path that marks a specific inode allocated, synchronously writes bitmap and descriptor updates, and initializes related block bitmap state if needed. `ext4_orphan_get()` validates an on-disk orphan number by checking bounds, bitmap allocation state, inode readability, truncation suitability, bad-inode state, and next-orphan bounds. `ext4_init_inode_table()` zeroes unused inode-table blocks under `alloc_sem` and marks the group inode table zeroed.

## Dependencies
The file depends on ext4 group descriptor and bitmap checksum helpers, JBD2 journal access, quota operations, fscrypt, POSIX ACLs, security/integrity xattrs, random generation, percpu and flex group counters, buffer-head I/O, block-device flushes, tracepoints, and directory hashing through `ext4fs_dirhash()` for Orlov top-directory placement.

## Integration Points
Directory and file creation paths call `__ext4_new_inode()`. Eviction and deletion paths call `ext4_free_inode()`. Fast commit replay uses `ext4_mark_inode_used()` and runs with `EXT4_FC_REPLAY`, which suppresses some bitmap corruption checks. Mount and recovery paths call `ext4_orphan_get()`, `ext4_count_free_inodes()`, `ext4_count_dirs()`, and lazyinit calls `ext4_init_inode_table()`.

## Risks
Bitmap and group descriptor updates must stay synchronized with checksums and counters. A missed counter update can skew allocation decisions; a missed checksum update can make a valid group appear corrupt. The new-inode path has many error exits after setting a bitmap bit or inserting an inode; quota drops, `iput()`, and nlink clearing must preserve consistency.

Fast commit replay intentionally bypasses some normal corruption gating, so replay callers must supply valid inode numbers and follow up with consistent metadata marking. No-journal reuse avoidance depends on approximate deletion timing and dirty buffer state, which is a policy preference rather than a correctness guarantee.

## Test and Build Signals
Build coverage spans optional ACL, security, integrity, encryption, project quota, and metadata checksum configurations. Runtime tests should cover inode creation for directories, regular files, symlinks, encrypted directories, default ACL inheritance, project inheritance, flex_bg placement, goal inode allocation, deletion/freeing, bitmap checksum corruption, orphan recovery, fast commit replay inode marking, inode count reporting, and lazy inode-table initialization with barriers.
