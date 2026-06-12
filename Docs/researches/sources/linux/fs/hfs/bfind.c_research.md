# Research: sources/linux/fs/hfs/bfind.c

## Purpose
`bfind.c` implements HFS B-tree search cursor initialization, record lookup, record read, and relative cursor movement across leaf nodes.

## Important APIs/data structures
Public functions are `hfs_find_init`, `hfs_find_exit`, `__hfs_brec_find`, `hfs_brec_find`, `hfs_brec_read`, and `hfs_brec_goto`. The central data structure is `struct hfs_find_data`, which stores the tree pointer, current bnode, allocated search/current key buffers, record index, key offset/length, and entry offset/length.

## Control flow
`hfs_find_init` validates inputs, allocates paired key buffers, records the tree, and locks the tree mutex with a subclass based on catalog, extents, or attribute tree CNID. `hfs_brec_find` starts at the root, verifies node height/type at each level, calls `__hfs_brec_find` for binary search within the node, follows index entries until a leaf is reached, and stores the leaf bnode in the cursor. `hfs_brec_read` wraps lookup plus record copying. `hfs_brec_goto` moves backward or forward by leaf links and recomputes offsets for the selected record.

## Dependencies
The file depends on `btree.h`, HFS bnode accessors, record length/key length helpers, tree key comparison callback, node type constants, CNID constants, nested mutex subclasses, and kernel allocation.

## Integration points
Catalog, extent, attribute, and HFS xattr code use these cursors to locate and traverse records. The caller fills `fd->search_key` before calling `hfs_brec_find`, and must call `hfs_find_exit` to drop the bnode and unlock the tree.

## Risks
`hfs_find_init` returns `-EINVAL` for unknown tree CNIDs after allocating key memory and setting `fd->tree`, without freeing or unlocking because no lock was taken; callers normally pass known trees, but this is a leak risk on invalid input. Binary search depends on valid nonzero key lengths and ordered B-tree records. Cursor movement assumes `fd->bnode` is valid and leaf links are consistent.

## Test/build signals
Build signals are helper prototype consistency with `btree.h`. Runtime tests should search exact and inexact catalog keys, traverse previous/next records across leaf boundaries, handle empty roots, detect corrupt key lengths, and verify tree locks are released after every find lifecycle.
