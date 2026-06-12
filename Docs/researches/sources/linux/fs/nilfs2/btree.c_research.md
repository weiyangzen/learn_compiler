# Research: sources/linux/fs/nilfs2/btree.c

## Purpose
`btree.c` implements NILFS's scalable block mapping backend for files and metadata once direct mapping is insufficient. It provides lookup, contiguous lookup, insertion, deletion, conversion from direct mapping, dirty propagation, segment assignment, GC assignment, and integrity checks for B-tree nodes.

## Important APIs/data structures
- `struct nilfs_btree_path` tracks buffers, sibling buffers, child indexes, DAT pointer requests, key-change context, and rebalancing callbacks per tree level.
- `nilfs_btree_init()` validates the root and attaches a B-tree node cache.
- `nilfs_btree_convert_and_insert()` converts direct mappings into a B-tree while inserting a new entry.
- `nilfs_btree_broken_node_block()` validates non-root node buffers read from storage.
- `nilfs_btree_ops` and `nilfs_btree_ops_gc` fill `struct nilfs_bmap_operations` for normal and GC modes.

## Control flow
Lookups start at the inline root node and descend through cached node blocks with `nilfs_btnode_submit_block()`, optionally prefetching leaf siblings for contiguous reads. Insertions allocate a data pointer first, then walk upward looking for room, a borrow/carry opportunity, a split, or root growth; selected operations are stored in path entries and committed after all allocations succeed. Deletions prepare pointer termination requests, then choose plain delete, borrow, concatenate, or shrink operations before committing. Propagation handles dirty data/node buffers by marking parent nodes dirty for physical pointers or by allocating replacement virtual block numbers in DAT and changing btnode cache keys. Assignment writes final disk addresses and fills `union nilfs_binfo` for segment construction; GC assignment updates DAT by moving virtual block mappings.

## Dependencies
The file depends on `btnode.c` for node-cache I/O and key moves, `dat.c` through `nilfs_dat_*` for virtual block lifetime and translation, `alloc`/`bmap` helpers for pointer allocation/end requests, `inode.c` block counters, and Linux slab, buffer-head, folio-batch, endian, and list primitives.

## Integration points
It is selected by the generic NILFS bmap layer and called from inode data mapping, metadata files, segment construction, and GC. `direct.c` invokes `nilfs_btree_convert_and_insert()` when direct pointers must grow into a B-tree. `gcinode.c` validates node blocks with `nilfs_btree_broken_node_block()`.

## Risks
This file is correctness-critical: node child counts, promoted keys, DAT lifetimes, and buffer-head references must remain synchronized. The checked source text contains duplicated statements in several areas, such as duplicate `ldptrs` assignment, duplicate `root = nilfs_btree_get_root()`, and a duplicated `goto out` after `nilfs_btree_prepare_propagate_v()`; these should be treated as review signals for accidental merge or transcription damage. Readahead and key-change paths also need careful handling of internal status codes (`-EEXIST`, `-EBUSY`) versus real errors.

## Test/build signals
Build must compile against current folio, xarray, bmap, and buffer-head APIs. Runtime coverage should include direct-to-B-tree conversion, large sparse files, truncation that shrinks B-trees, GC relocation of node and data blocks, contiguous read lookup, metadata corruption handling, and ENOSPC/ENOMEM unwind paths.
