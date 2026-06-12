# Research: sources/linux/fs/hfsplus/extents.c

## Purpose
Manages HFS+ data/resource fork extent mapping, overflow extent records, allocation-block bitmap updates, file extension, fork freeing, and truncation.

## Important APIs/Data Structures
Exports `hfsplus_ext_cmp_key()`, `hfsplus_ext_write_extent()`, `hfsplus_get_block()`, `hfsplus_free_fork()`, `hfsplus_file_extend()`, and `hfsplus_file_truncate()`. Uses eight-entry `hfsplus_extent_rec`, `struct hfsplus_fork_raw`, per-inode `first_extents` and `cached_extents`, `extent_state` flags, allocation counters, and HFS+ extents B-tree keys.

## Control Flow
Block mapping converts logical file blocks to allocation blocks, extends if needed, resolves inline extents first, then reads/caches overflow extents under the inode extents lock. Extending allocates blocks from the allocation bitmap near the last extent, optionally zeroes them, appends to inline or cached extents, or inserts a new overflow record. Freeing and truncation release allocation bitmap ranges, remove overflow records past the new end, and mark allocation/extents metadata dirty.

## Dependencies
Uses B-tree find/mutation helpers, HFS+ allocation bitmap APIs, inode dirty helpers, superblock allocation geometry, page-cache write-begin for expanding truncates, and `sb_issue_zeroout()` for unused-node zeroing cases.

## Integration Points
Called by HFS+ address-space operations, B-tree node reservation, catalog deletion for resource forks, and inode truncate/writeback code outside this subset.

## Risks
Extents code deliberately drops the extents tree lock while freeing allocation blocks in some paths, so lock ordering and cached search state must remain valid. Allocation-file capacity is checked before extending. Partial free errors are logged while cleanup attempts continue.

## Test/Build Signals
Signals include large file writes crossing inline extents, metadata B-tree growth, truncation, delete/free-space recovery, resource fork deletion, and fsck-clean extents/bitmap after stress tests.
