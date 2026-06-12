# Research: sources/linux/fs/ext4/resize.c

## Purpose

`resize.c` implements online ext4 filesystem growth. It can extend the current final block group, add new block groups, add flex groups, update group descriptors and backup metadata, consume reserved group descriptor table blocks, and convert from `resize_inode` to `meta_bg` when reserved descriptors are exhausted.

The file does not implement online shrinking. Its core strategy is to validate and initialize new metadata outside the live filesystem view, then journal the descriptor and superblock changes that make new groups visible.

## Important APIs and Data Structures

- `ext4_resize_begin()` validates permission and mount state, then serializes resizing with `EXT4_FLAGS_RESIZING`.
- `ext4_resize_end()` clears the resize flag and optionally updates overhead.
- `ext4_group_extend()` extends only the current last group.
- `ext4_group_add()` adds one fully described group from an ioctl-style input.
- `ext4_resize_fs()` is the main resize-to-block-count entry point.
- `struct ext4_new_flex_group_data` groups new `ext4_new_group_data` records and block group flags for flex-group addition.
- `ext4_kvfree_array_rcu()` safely frees RCU-published arrays such as group descriptor pointers after resize replacement.
- Helper paths include `setup_new_flex_group_blocks()`, `ext4_add_new_descs()`, `ext4_setup_new_descs()`, `ext4_update_super()`, `update_backups()`, and `ext4_convert_meta_bg()`.

## Control Flow

Online resize starts with `ext4_resize_begin()`, which requires `CAP_SYS_RESOURCE`, rejects inconsistent resize-inode state, refuses backup-superblock mounts, refuses filesystems with recorded errors, rejects sparse_super2, and sets the resizing flag.

`ext4_resize_fs()` first checks that the target block exists on the device and trims bigalloc targets to a cluster boundary. It rejects shrinking and no-op requests, computes old and new group and descriptor counts, opens the resize inode if needed, and may reduce the requested size to the largest range covered by reserved GDT blocks. If reserved descriptors are exhausted, it converts to `meta_bg` and retries.

If the current last group is partial, `ext4_group_extend_no_check()` journals the superblock size increase and calls `ext4_group_add_blocks()` to free the new blocks into the existing group's bitmap. After that, new groups are added in flex-group batches. `ext4_setup_next_flex_gd()` describes the next batch, `ext4_alloc_group_tables()` chooses locations for block bitmaps, inode bitmaps, and inode tables, and `ext4_flex_group_add()` performs the actual addition.

`ext4_flex_group_add()` first initializes out-of-range metadata blocks through `setup_new_flex_group_blocks()`, including backup superblocks, GDT backups, bitmaps, and inode tables. It then starts the main resize transaction, gets superblock write access, adds or extends group descriptor blocks through `ext4_add_new_descs()`, writes each new group descriptor through `ext4_setup_new_descs()`, and finally calls `ext4_update_super()` to publish new block and inode counts and increment `s_groups_count`.

After successful publication, `update_backups()` refreshes backup superblocks and backup GDT blocks. Backup update failure does not roll back the resize; it clears the valid-filesystem state so fsck will repair backups later.

## Dependencies

This file depends on ext4 superblock, group descriptor, block bitmap, inode bitmap, inode table, multi-block allocator, flex_bg, bigalloc, sparse_super, resize_inode, meta_bg, and metadata checksum helpers. It uses JBD2 transactions and journal credit extension throughout resize operations.

Important external calls include `ext4_sb_bread()`, `sb_getblk()`, `sb_issue_zeroout()`, `ext4_journal_start_sb()`, `ext4_journal_get_write_access()`, `ext4_handle_dirty_metadata()`, `ext4_mb_alloc_groupinfo()`, `ext4_mb_add_groupinfo()`, `ext4_alloc_flex_bg_array()`, `ext4_group_add_blocks()`, `ext4_free_blocks()`, and checksum setters for bitmaps and group descriptors.

RCU is used because resize can replace arrays visible to concurrent readers, notably `s_group_desc`.

## Integration Points

Resize entry points are reached from ext4 ioctl and remount resize paths. `ext4_resize_begin()` and `ext4_resize_end()` provide serialization and final overhead refresh around those calls.

The block allocator is integrated by allocating group info before groups are live and by updating free cluster counters, per-flex-group counters, and group descriptors when groups become visible.

Superblock publication integrates with reader memory ordering. `ext4_update_super()` updates dependent size, free-space, inode, descriptor, and overhead fields before an `smp_wmb()` and only then increases `s_groups_count`.

Reserved GDT handling integrates with the resize inode. When a new primary descriptor block is needed, `add_new_gdb()` verifies the resize inode reserved it, removes it from the double-indirect reservation, and publishes a larger `s_group_desc` array. When descriptors run out, `ext4_convert_meta_bg()` clears resize_inode, enables meta_bg, and frees the resize inode block.

## Risks

Online resize has limited rollback. Many helpers explicitly validate possible failures before modifying live metadata because journal transactions cannot undo arbitrary in-memory publication after partial progress.

Publishing new groups requires strict ordering. If `s_groups_count` becomes visible before descriptors, bitmaps, inode tables, allocator group info, or counters are initialized, concurrent allocation could use invalid metadata.

Backup metadata update failures are tolerated but leave the filesystem requiring fsck. This is intentional, but monitoring should treat those warnings as serious.

Feature interactions are complex. resize_inode, meta_bg, sparse_super, flex_bg, bigalloc, metadata checksums, and group descriptor checksums each affect metadata placement and initialization. Sparse_super2 is explicitly rejected for online resize.

## Test and Build Signals

Build signals include ext4 with resize_inode, meta_bg, flex_bg, bigalloc, metadata_csum, and sparse_super combinations. Runtime tests should cover extending a partial last group, adding one group, adding multiple flex groups, consuming reserved GDT blocks, converting to meta_bg, resizing bigalloc filesystems to unaligned device sizes, and attempting unsupported shrink or sparse_super2 resize.

Good validation signals include successful mount after resize, correct block and inode counts, allocator use of new groups, clean `e2fsck`, valid backup superblocks and GDTs, no RCU or lockdep warnings, and correct behavior after crash injection at metadata initialization, descriptor publication, and backup update phases.
