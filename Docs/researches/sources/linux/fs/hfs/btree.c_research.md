# Research: sources/linux/fs/hfs/btree.c

## Purpose
Opens, closes, writes, and expands HFS B-trees. It validates the catalog and extents overflow trees from their on-disk header nodes and manages the B-tree node allocation bitmap.

## Important APIs/Data Structures
`hfs_btree_open()` constructs `struct hfs_btree` for `HFS_EXT_CNID` or `HFS_CAT_CNID`. `hfs_btree_close()` releases cached `struct hfs_bnode` objects. `hfs_btree_write()` writes mutable tree header fields. `hfs_bmap_reserve()`, `hfs_bmap_alloc()`, and `hfs_bmap_free()` reserve, allocate, and free B-tree nodes in map records. It relies on `struct hfs_btree_header_rec`, B-node descriptors, page cache folios/pages, and the HFS inode fork state.

## Control Flow
Open allocates a tree, creates or finds the special B-tree inode, initializes its fork from MDB extents, reads node zero, parses the header record, validates node size and max key length, and computes page geometry. Allocation reserves physical file space, scans the header/map bitmap for a clear bit, marks it allocated, and returns a zeroed B-node. Freeing locates the corresponding map record and clears the bit.

## Dependencies
Uses `hfs_inode_read_fork()`, `hfs_ext_find_block()`, `hfs_extend_file()`, `hfs_aops`, `hfs_btree_aops`, `hfs_bnode_*()`, page-cache helpers, and block-buffer reads.

## Integration Points
Mounted from `hfs_mdb_get()` for both mandatory trees. Catalog and extent code hold `tree_lock` through find data and call allocation helpers before inserts that may split nodes.

## Risks
The code assumes a valid header node after initial checks; corrupt map records can still produce allocation/free failures. `hfs_bmap_new_bmap()` contains a panic path when no free nodes exist. Open manually reads raw blocks into a folio before normal mapping use, so block-size and extent calculations are sensitive.

## Test/Build Signals
No direct tests. Signals are successful HFS mount, catalog lookup, file growth, and fsck-clean images after mutation. Compile coverage depends on B-node, B-find, inode, extent, and MDB code.
