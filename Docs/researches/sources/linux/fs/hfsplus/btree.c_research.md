# Research: sources/linux/fs/hfsplus/btree.c

## Purpose
Opens, validates, writes, expands, allocates, and frees nodes for HFS+ B-trees, including catalog, extents overflow, and attributes trees.

## Important APIs/Data Structures
`hfsplus_calc_btree_clump_size()` chooses metadata-file clump sizes. `hfs_btree_open()` validates tree headers and sets comparators. `hfs_btree_close()` releases cached nodes. `hfs_btree_write()` persists header fields. `hfs_bmap_reserve()`, `hfs_bmap_alloc()`, and `hfs_bmap_free()` manage node allocation bits. Local `struct hfs_bmap_ctx` tracks map-record page iteration.

## Control Flow
Open reads node zero through the metadata inode, parses and validates the header, selects key comparators based on tree ID and HFSX key type, verifies big-key/power-of-two/node-count invariants, then checks bit zero in the map record and forces read-only on suspected bitmap corruption. Allocation reserves file space via `hfsplus_file_extend()`, scans map records for a clear bit, marks it, updates tree header, and creates a node. Free clears the map bit and updates free counts.

## Dependencies
Uses `hfsplus_iget()`, HFS+ inode allocation state, B-node helpers, catalog/extents/attributes key comparators, page-cache APIs, and HFS+ raw volume flags.

## Integration Points
Opened by HFS+ superblock code for metadata trees. Used beneath catalog, extent, attribute, and B-node deletion flows.

## Risks
Map-record handling is corruption-sensitive; the file includes explicit validation and read-only fallback for bit-zero failure. Allocation requires `tree_lock`, enforced with lockdep assertions. Clump sizing affects fragmentation and space behavior for metadata files.

## Test/Build Signals
Signals include mounting HFS+ and HFSX volumes, creating enough records to grow B-trees, deleting records to free nodes, and verifying read-only fallback on crafted bad btree bitmap images.
