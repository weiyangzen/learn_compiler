# Research: sources/linux/fs/xfs/libxfs/xfs_dquot_buf.c

## Purpose

`xfs_dquot_buf.c` implements buffer verification, repair initialization, timestamp conversion, and quota-inode loading/creation helpers for XFS disk quota records. It validates individual `xfs_disk_dquot` structures and full `xfs_dqblk` records, defines buffer operations for quota buffers and quota readahead, and integrates quota metadata with legacy superblock inode fields or metadata directories.

## Important APIs And Data Structures

- `xfs_calc_dquots_per_chunk` computes how many `struct xfs_dqblk` records fit in a basic-block-sized buffer.
- `xfs_dquot_verify` validates one `xfs_disk_dquot`: magic, version, type, bigtime compatibility, id, and quota grace timer consistency.
- `xfs_dqblk_verify` adds crc-era uuid checking around `xfs_dquot_verify`.
- `xfs_dqblk_repair` zeroes and initializes a dquot block for quotacheck-style repair and updates crc when enabled.
- `xfs_dquot_buf_ops` and `xfs_dquot_buf_ra_ops` provide normal and readahead buffer verifier hooks.
- `xfs_dquot_from_disk_ts` and `xfs_dquot_to_disk_ts` translate quota timers between on-disk 32-bit fields and incore `time64_t`, including bigtime encoding.
- `xfs_dqinode_sick_mask`, `xfs_dqinode_load`, `xfs_dqinode_metadir_create`, `xfs_dqinode_mkdir_parent`, and `xfs_dqinode_load_parent` manage quota metadata inode loading and health reporting.

Key data structures are `xfs_disk_dquot`, `xfs_dqblk`, quota type identifiers, quota buffer ops, and metadir update structures.

## Control Flow

Normal read verification first checks crc for every dquot in the buffer with `xfs_dquot_buf_verify_crc`. If crc passes or is not enabled, `xfs_dquot_buf_verify` walks each record, deriving the first id and requiring subsequent records in the buffer to increase monotonically. Failures report buffer verifier errors unless the read is readahead.

Readahead verification is intentionally quiet: crc or structure failure sets `-EIO` and clears `XBF_DONE`, so a later normal read can perform full reporting. Write verification validates structure only; comments state that crc calculation happens when a dquot is flushed into the buffer after updates.

`xfs_dquot_verify` permits id zero records to pass after structural checks, which supports uninitialized quota slots. For nonzero ids, it verifies that exceeded soft limits have active timers.

Quota inode loading uses legacy superblock quota inode numbers when metadata directories are not enabled, otherwise it loads quota files by path below the quota metadir. It validates that loaded quota inodes use extent or btree data fork formats and have project id zero, marking the corresponding quota health bit on corruption.

## Dependencies

The file depends on XFS quota constants and type helpers, buffer checksum and verifier APIs, mount feature checks for crc and bigtime, transaction inode loading, health marking, metadata directory helpers, and metafile type/path helpers.

## Integration Points

Quota buffer ops are used by quota I/O paths to validate on-disk dquot chunks. Repair helpers are intended for quotacheck-style initialization. Quota inode helpers integrate quota metadata with either legacy superblock pointers or newer metadata directories, and they report corruption into filesystem health state.

## Risks

The verifier derives the expected id sequence from the first dquot in a buffer, so corruption of the first id can make a later record look like the failing one. Bigtime flags must match filesystem support or timers will be misinterpreted. Write verification relies on separate flush code to update crc, so callers must preserve that ordering. Metadir quota loading has two layout modes, and callers must pass the correct parent directory when metadata directories are enabled.

## Test And Build Signals

Build signals include successful linkage of quota buffer ops and metadir-only helpers under kernel and non-kernel build conditionals. Runtime signals should include quota buffer reads with and without crc, readahead failure retry behavior, quotacheck repair, bigtime quota timers, legacy quota inode loading, metadir quota inode creation/loading, and health marking when quota metadata is corrupt. Negative tests should cover bad magic, bad type masks, unsupported bigtime flags, id mismatches, bad uuid, and exceeded soft limits without timers.
