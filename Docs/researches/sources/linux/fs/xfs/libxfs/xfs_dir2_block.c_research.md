# Research: sources/linux/fs/xfs/libxfs/xfs_dir2_block.c

## Purpose
Implements XFS single-block directory format operations. A block-format directory stores data entries, an embedded sorted leaf array, and a tail in one directory block. This file verifies and initializes block buffers, adds/lookups/removes/replaces names, compacts stale leaf entries, and converts between shortform, block, and leaf formats.

## Important APIs/Data Structures
- `xfs_dir_startup` precomputes hash values for `.` and `..` used during shortform-to-block conversion.
- `xfs_dir3_block_buf_ops`, `xfs_dir3_block_verify`, read/write verifiers, and `xfs_dir3_block_header_check` validate single-block directory metadata.
- `xfs_dir3_block_read` reads the data block with block-format verifier and owner checks.
- `xfs_dir3_block_init` initializes v2 or v3 block headers and transaction buffer type.
- `xfs_dir2_block_need_space` determines whether a new entry can fit, whether stale leaf slots can be reused, and whether compaction is required.
- `xfs_dir2_block_compact` compacts stale embedded leaf entries while keeping one stale entry for insertion.
- `xfs_dir2_block_addname`, `xfs_dir2_block_lookup`, `xfs_dir2_block_removename`, and `xfs_dir2_block_replace` implement format-specific directory operations.
- `xfs_dir2_leaf_to_block` and `xfs_dir2_sf_to_block` handle conversion into block format from larger and smaller formats.

## Control Flow
Add flow reads the block, computes the new data entry size, asks `xfs_dir2_block_need_space` for an entry/free-slot plan, and either returns a just-check result, converts to leaf format if full, compacts stale leaf entries if useful, inserts a hash-sorted leaf record, consumes free space for the data entry, writes the dirent payload and tag, logs modified ranges, and validates the block.

Lookup flow uses `xfs_dir2_block_lookup_int`, which binary-searches the embedded leaf array by hash, backs up to the first matching hash, scans through duplicate hashes, skips stale dataptrs, compares names through `xfs_dir2_compname`, and returns the buffer plus entry index. The public lookup then fills `args->inumber` and file type, handles case-insensitive result reporting, and releases the buffer.

Remove flow looks up the entry, frees the data-entry space, marks the leaf address stale, increments the tail stale count, updates bestfree metadata, and attempts block-to-shortform conversion if the remaining entries fit in the inode literal area. Replace flow looks up the entry and updates only inode number and file type.

Conversion from leaf to block verifies that extra data blocks can be trimmed, checks that the data block has enough trailing free space for the embedded leaf/tail, initializes block format, compacts non-stale leaf entries into the data block, frees the old leaf block, and optionally shrinks to shortform. Conversion from shortform to block allocates block zero, initializes data/block headers, creates `.` and `..`, copies shortform entries preserving offsets and holes, sorts leaf entries, and logs the result.

## Dependencies
- Includes XFS platform, format/log headers, mount, inode, transaction, bmap, buffer item, dir2 public/private helpers, error, trace, log, and health headers.
- Depends on data-block helpers such as `xfs_dir3_data_init`, `xfs_dir3_data_read`, `xfs_dir2_data_use_free`, `xfs_dir2_data_make_free`, `xfs_dir2_data_freescan`, and data logging helpers.
- Depends on format conversion helpers outside this file such as `xfs_dir2_block_to_leaf`, `xfs_dir2_block_to_sf`, `xfs_dir2_block_sfsize`, and leaf trim helpers.
- Uses DA helpers for hashing, block reads, and inode shrink.

## Integration Points
- Called by generic dispatch in `xfs_dir2.c` when `xfs_dir2_format` classifies a directory as `XFS_DIR2_FMT_BLOCK`.
- Converts upward to leaf format when the block cannot fit a new entry and downward to shortform when removals make the directory small.
- Supplies `xfs_dir3_block_buf_ops` to DA buffer read paths for metadata verification.
- Shares on-disk layout definitions and pointer helpers from `xfs_da_format.h` and `xfs_dir2.h`.

## Risks
- Embedded leaf entries grow backward from the end of the block while data entries grow forward; insertion must preserve the gap and log exact ranges.
- Stale leaf handling and compaction are subtle because one stale slot may be retained for insertion while other stale slots become free space.
- Duplicate hashes and case-insensitive comparisons require scanning all same-hash entries before reporting absence.
- Conversion paths rewrite block headers and free old metadata blocks; failures must leave logged metadata consistent.
- v3 CRC/owner/uuid/block-number verification must be updated on writes and checked on reads.

## Test/Build Signals
- Directory tests should cover create, lookup, remove, and replace within single-block directories, including duplicate hash and case-insensitive cases.
- Boundary tests around maximum block capacity should force block-to-leaf conversion and leaf-to-block shrink.
- Removal tests should force block-to-shortform conversion.
- Metadata verifier tests should cover bad block magic, owner, CRC, bestfree state, and embedded leaf/tail corruption.
