# Research: sources/linux/fs/ocfs2/resize.c

## Purpose
`resize.c` implements OCFS2 online volume growth for the global bitmap. It supports extending the last existing cluster group and adding a new group descriptor to the global bitmap chain. It also updates primary and backup superblocks after successful bitmap growth.

## Important APIs/Data Structures
- `ocfs2_group_extend()`: extends the current filesystem to the end of the last existing group.
- `ocfs2_group_add()`: adds a new group descriptor to the global bitmap.
- `struct ocfs2_new_group_input`: user/kernel input for adding a group; includes group block, chain, cluster count, and free count.
- `ocfs2_calc_new_backup_super()`: identifies backup superblock locations newly covered by the extended last group and marks or clears those bits in the group bitmap.
- `ocfs2_update_last_group_and_inode()`: journals updates to the last group descriptor and global bitmap inode.
- `ocfs2_update_super_and_backups()` and `update_backups()`: update primary superblock and backup superblocks with new cluster counts.

## Control Flow
`ocfs2_group_extend()` rejects emergency read-only state, negative input, and zero-work input. It gets the global bitmap inode, serializes with `inode_lock()`, takes the OCFS2 inode lock exclusive, validates the bitmap dinode, checks that the disk format supports online extension of the current group size, locates the last group descriptor, verifies the requested new clusters fit inside that group, starts a journal transaction, updates the last group and bitmap inode, and finally updates superblocks.

`ocfs2_update_last_group_and_inode()` journals the group descriptor first. It increases `bg_bits` and `bg_free_bits_count`, marks newly present backup superblock locations allocated if backup superblocks are enabled, recomputes `bg_contig_free_bits`, then journals the bitmap inode and updates the chain record totals, free counts, inode total bits, inode cluster count, and in-memory size/cluster fields. If inode journaling access fails after group mutation, it rolls back group changes made in memory.

`ocfs2_group_add()` gets and locks the global bitmap inode, verifies online resize format support, reads the new group descriptor from disk, validates the input against current bitmap state and the group descriptor, marks the group buffer uptodate, starts a transaction, links the new group into the target chain, updates chain totals/free counts, bitmap totals/used counts, bitmap inode size/cluster fields, and superblocks. If the transaction fails after caching the group descriptor, it removes the buffer from cache on error.

Backup superblock updates are best-effort. `ocfs2_update_super_and_backups()` writes the primary superblock with the increased cluster count and then updates backup superblocks if the feature is enabled. Failure logs a warning and asks for fsck, but resize metadata updates are not rolled back.

## Dependencies
This file depends on OCFS2 allocation metadata, cluster group descriptors, global bitmap system inode lookup, inode locking, journaling, DLM glue, metadata validation, synchronous block I/O, backup-superblock helpers, and tracepoints.

It uses `GLOBAL_BITMAP_SYSTEM_INODE`, `OCFS2_GROUP_EXTEND_CREDITS`, `OCFS2_GROUP_ADD_CREDITS`, and compatibility feature checks such as `OCFS2_FEATURE_COMPAT_BACKUP_SB`.

## Integration Points
- Exported through declarations in `resize.h`.
- Called by OCFS2 resize/ioctl paths that prepare `struct ocfs2_new_group_input` or request group extension.
- Updates allocator-visible global bitmap chain records, group descriptors, bitmap inode size, and superblock cluster totals.
- Coordinates with backup superblock maintenance so future mounts/fsck see the new volume size.

## Risks
- Online resize is refused for older/smaller disk layouts where the global bitmap group size does not match the current supported group bitmap size.
- Superblock and backup-superblock updates are best-effort after journaled bitmap updates; failure is nonfatal but requires fsck repair.
- Input validation in `ocfs2_verify_group_and_input()` must reject groups inside the current volume, wrong chains, overflow, invalid free counts, partial last group state, and incorrect group block placement.
- `ocfs2_update_last_group_and_inode()` has an in-memory rollback path for group descriptor changes if inode journaling access fails, but once committed, later superblock update failures remain external repair work.

## Test/Build Signals
- Build should validate prototypes in `resize.h` and journal/group descriptor helper availability.
- Runtime signals include tracepoints `trace_ocfs2_group_extend`, `trace_ocfs2_group_add`, and `trace_ocfs2_update_last_group_and_inode`, plus validation errors for old disk layout and invalid group inputs.
- Functional scenarios should cover zero-cluster extend, invalid negative extend, extending a not-yet-full last group, adding a new full group after a full last group, backup-superblock feature handling, and forced I/O failure of superblock backup updates.
