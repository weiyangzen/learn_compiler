# Research: sources/linux/fs/xfs/libxfs/xfs_dir2_data.c

## Purpose

`xfs_dir2_data.c` implements the shared data-block machinery for XFS directory formats that store names in directory data blocks. It verifies v2/v3 data and block-format directory buffers, initializes new data blocks, logs modified directory data regions, and maintains the per-block `bestfree` table that summarizes the three largest free regions in a directory data block.

The file is the low-level allocator for directory entries inside one directory data block. Higher layers in the block, leaf, and node directory implementations call into it to consume free regions for new entries, turn removed entries back into free space, and keep on-disk free-space summaries consistent.

## Important APIs And Data Structures

- `xfs_dir2_data_bestfree_p` returns the correct `bestfree` array location for crc and non-crc directory block headers.
- `xfs_dir2_data_entry_tag_p`, `xfs_dir2_data_get_ftype`, and `xfs_dir2_data_put_ftype` abstract variable entry layout details such as optional file type bytes and trailing offset tags.
- `__xfs_dir3_data_check` performs full structural validation of data or block-format directory buffers: magic, entry boundaries, tags, inode numbers, file types, bestfree ordering, free-entry coalescing, and block leaf consistency.
- `xfs_dir3_data_buf_ops` and the readahead variant define read/write/struct verifiers for directory data buffers.
- `xfs_dir3_data_read`, `xfs_dir3_data_readahead`, and `xfs_dir3_data_header_check` are the external read paths with owner checks that cannot be handled by the generic buffer verifier.
- `xfs_dir3_data_init` formats a new directory data block with a v2 or v3 header and one free entry covering the data area.
- `xfs_dir2_data_make_free` and `xfs_dir2_data_use_free` are the core mutation routines for merging or splitting `xfs_dir2_data_unused` records.
- `xfs_dir2_data_freescan`, `xfs_dir2_data_freeinsert`, and `xfs_dir2_data_freefind` rebuild or query the three-slot `bestfree` summary.

Key on-disk structures handled here are `xfs_dir2_data_hdr`, `xfs_dir3_data_hdr`, `xfs_dir2_data_entry`, `xfs_dir2_data_unused`, and `xfs_dir2_data_free`.

## Control Flow

Read verification starts in `xfs_dir3_data_read_verify`: crc filesystems first validate the block checksum, then `xfs_dir3_data_verify` checks magic, uuid, block address, log sequence number, and calls `__xfs_dir3_data_check`. Readahead uses `xfs_dir3_data_reada_verify` because the first directory block might actually be block format; it switches buffer ops to either block or data verification based on magic.

Initialization through `xfs_dir3_data_init` allocates a buffer in the directory data fork, zeroes the header region, writes v2 or v3 metadata, seeds `bestfree[0]`, creates one `XFS_DIR2_DATA_FREE_TAG` unused record, logs the header and unused record, and returns the buffer to the caller.

Entry allocation with `xfs_dir2_data_use_free` validates that the requested range lies inside an existing unused record, removes or splits that record depending on whether the requested range consumes the front, back, middle, or all of the free entry, updates `bestfree` directly when possible, and asks the caller to rescan if the three-slot summary can no longer be updated locally.

Entry removal with `xfs_dir2_data_make_free` detects adjacent free entries before and after the target byte range. It either creates a new unused record or merges with one or both neighbors, updates tags and lengths, adjusts `bestfree`, and requests a rescan when the summary might have lost track of a better candidate.

## Dependencies

The file depends on directory geometry from `xfs_da_geometry`, mount feature checks such as `xfs_has_crc` and `xfs_has_ftype`, directory hash/name verification helpers, transaction buffer logging, XFS buffer verifiers, and health reporting. It calls external directory block helpers when readahead discovers block-format data and uses transaction APIs such as `xfs_da_read_buf`, `xfs_da_get_buf`, `xfs_trans_log_buf`, and `xfs_trans_buf_set_type`.

## Integration Points

The block, leaf, node, and shortform conversion paths rely on these helpers to maintain data blocks. `xfs_dir2_leaf.c` and `xfs_dir2_node.c` use the free-space mutation APIs for add/remove operations. `xfs_dir2_priv.h` exposes the data APIs and inline entry-size helpers to the rest of the dir2 implementation. The verifier operations integrate with the XFS buffer cache and with metadata health marking through `xfs_dirattr_mark_sick` and `xfs_da_mark_sick`.

## Risks

The highest-risk behavior is `bestfree` maintenance. If the direct update cases miss a scenario, later adds can allocate from bad offsets or miss available space. Entry size and tag calculations depend on filetype feature flags and alignment, so feature mismatches can produce silent layout errors. The code also accepts both block and data formats in some verification paths, so incorrect magic transitions during format conversion can corrupt later assumptions. Owner checks happen after generic verification, making callers responsible for passing the correct owner.

## Test And Build Signals

Important build signals include successful compilation of exported symbols referenced by `xfs_dir2_priv.h` and correct buffer-op type assignments for data, block, and readahead reads. Runtime test signals should include directory create/unlink/rename workloads across shortform, block, leaf, and node formats; fsck or scrub validation of bestfree tables; metadata crc read/write coverage; no-space-reservation remove paths; and forced corruption tests for bad tags, overlapping free entries, stale leaf references, and invalid file types.
