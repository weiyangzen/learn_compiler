# Research: sources/linux/fs/ext4/orphan.c

## Purpose

`orphan.c` implements ext4 orphan inode tracking and cleanup. Orphan tracking protects crash consistency for inodes that have been unlinked but remain open, and for linked inodes whose truncation can span multiple transactions.

The file supports two on-disk mechanisms: the legacy singly linked orphan list rooted in the superblock and the newer orphan file feature, where orphan inode numbers are stored in preallocated orphan-file blocks.

## Important APIs and Data Structures

- `ext4_orphan_add()` records an inode as orphaned in memory and on disk.
- `ext4_orphan_del()` removes an inode from orphan tracking after cleanup completes.
- `ext4_orphan_cleanup()` runs at mount recovery time to delete unreferenced inodes or finish truncating linked inodes.
- `ext4_init_orphan_info()` loads and validates the orphan file when the orphan_file feature is enabled.
- `ext4_release_orphan_info()` releases pinned orphan-file buffer heads.
- `ext4_orphan_file_empty()` reports whether all orphan-file slots are free.
- `struct ext4_orphan_info` and its `of_binfo` array are accessed through `EXT4_SB(sb)->s_orphan_info`.
- `EXT4_STATE_ORPHAN_FILE` and `EXT4_I(inode)->i_orphan_idx` identify inodes tracked through the orphan file.

## Control Flow

Normal orphan addition starts in `ext4_orphan_add()`. It skips filesystems without a journal and bad inodes, verifies the inode is not already tracked, and prefers `ext4_orphan_file_add()` when orphan-file blocks exist. If the orphan file is full, it falls back to the legacy superblock list.

`ext4_orphan_file_add()` chooses a starting orphan-file block based on CPU number, atomically reserves a free-entry count, gets journal write access to the block, finds an empty slot with `cmpxchg()`, writes the inode number, records the slot index in the inode, sets `EXT4_STATE_ORPHAN_FILE`, and dirties the orphan-file metadata.

Legacy orphan addition reserves inode and superblock write access, inserts the inode at the head of `s_last_orphan`, adds it to the in-memory `s_orphan` list under `s_orphan_lock`, updates the superblock checksum, and marks both superblock and inode metadata dirty.

Deletion starts in `ext4_orphan_del()`. If the inode was tracked in the orphan file, `ext4_orphan_file_del()` clears its slot and increments the block's free-entry counter. Legacy deletion removes the inode from the in-memory list and either updates the superblock head or the previous orphan inode's `NEXT_ORPHAN` pointer, then clears the removed inode's orphan pointer.

Mount-time cleanup in `ext4_orphan_cleanup()` first checks for no work, read-only devices, unsupported feature sets, and filesystems already in error state. It temporarily allows write work for read-only mounts and enables quota handling when needed. It then walks the legacy `s_last_orphan` chain and every nonzero orphan-file slot. `ext4_process_orphan()` truncates linked inodes and drops unlinked inodes with `iput()`.

## Dependencies

The file depends on ext4 core structures, inode lookup, journal metadata access, quota initialization, truncate, and error reporting. Key calls include `ext4_iget()`, `ext4_orphan_get()`, `ext4_truncate()`, `ext4_reserve_inode_write()`, `ext4_mark_iloc_dirty()`, `ext4_handle_dirty_metadata()`, `ext4_superblock_csum_set()`, and quota helpers such as `dquot_initialize()` and `ext4_enable_quotas()`.

The orphan-file checksum path uses `ext4_chksum()`, metadata checksum feature checks, and the JBD2 buffer trigger `ext4_orphan_file_block_trigger()`.

## Integration Points

Directory mutation code calls `ext4_orphan_add()` when unlink, rmdir, tmpfile, or failed inode creation leaves a zero-link inode that must survive until final cleanup. Truncate paths use the same mechanism for linked inodes that need crash-safe truncation.

Mount recovery calls `ext4_init_orphan_info()` to pin and validate orphan-file blocks and `ext4_orphan_cleanup()` to replay orphan cleanup after journal recovery. Unmount or failed mount paths call `ext4_release_orphan_info()`.

Journaling is required for normal orphan tracking. The code also handles the special recovery state where no active journal is present but the filesystem mount state still indicates orphan cleanup is required.

## Risks

The orphan list must stay consistent across crashes and error paths. A stray in-memory orphan entry after failed on-disk update can cause unmount-time failures, so `ext4_orphan_add()` explicitly removes the in-memory entry if dirtying the on-disk list fails.

Orphan-file allocation is concurrent. The code uses atomic free-entry counters and slot-level `cmpxchg()`, but corrupted blocks or constant allocation churn can cause repeated slot scans; it bails out to the legacy list after a bounded number of loops.

Cleanup runs during mount and may temporarily write to a filesystem that was requested read-only. Quota enabling and disabling must be balanced so orphan cleanup accounts freed blocks and inodes correctly.

Checksum and magic validation protect orphan-file blocks. If validation is weakened, corrupted orphan-file slots could cause wrong inode cleanup.

## Test and Build Signals

Build signals include ext4 with and without `CONFIG_QUOTA`, with and without the orphan_file and metadata_csum features. Runtime tests should cover unlink-open-crash recovery, truncate-crash recovery, orphan-file slot allocation and deletion, fallback from full orphan file to legacy list, and cleanup on read-only requested mounts.

Useful validation signals are clean mount recovery logs, correct deletion/truncation counts, `ext4_orphan_file_empty()` after cleanup, quota accounting consistency, and fsck reports without orphan-list errors after crash-injection tests.
