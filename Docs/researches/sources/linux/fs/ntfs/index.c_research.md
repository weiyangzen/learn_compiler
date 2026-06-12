# Research: sources/linux/fs/ntfs/index.c

## Purpose

`index.c` implements generic NTFS index handling for resident `$INDEX_ROOT`, nonresident `$INDEX_ALLOCATION`, and associated `$BITMAP` attributes. It provides B-tree lookup, ordered traversal, filename insertion/removal, index block validation, MST-protected block I/O, root-to-allocation reparenting, node splitting, bitmap allocation, and delete rebalancing primitives used primarily by directory indexes.

## Important APIs/data structures

- `ntfs_index_context` from `index.h` is the central cursor/resource owner for lookup, traversal, insertion, deletion, and dirty writeback.
- `ntfs_index_entry_inconsistent()` validates index-entry key/data bounds and filename-specific key length.
- `ntfs_index_ctx_get()`, `ntfs_index_ctx_put()`, and `ntfs_index_ctx_reinit()` allocate, free, and reset contexts.
- `ntfs_index_lookup()` searches an index for a key and leaves the context positioned on the found entry or insertion point.
- `ntfs_index_entry_mark_dirty()` and `ntfs_icx_ib_sync_write()` mark or synchronously write modified entries.
- `ntfs_index_add_filename()` builds a directory index entry from a `$FILE_NAME` attribute and inserts it.
- `ntfs_index_remove()` and `ntfs_index_rm()` remove entries from indexes.
- `ntfs_ia_open()`, `ntfs_index_walk_down()`, and `ntfs_index_next()` support allocation-backed traversal.
- Internal helpers operate on `struct index_header`, `struct index_entry`, `struct index_root`, `struct index_block`, and `$BITMAP` bits.

## Control flow

Lookup begins with `ntfs_ir_lookup()` of resident `$INDEX_ROOT`, validates block size and collation rule, then calls `ntfs_ie_lookup()` over the root index header. `ntfs_ie_lookup()` iterates entries, bounds checks them, compares through `ntfs_collate()`, returns success, `-ENOENT` with insertion position, or `-EAGAIN` with a child VCN. On descent, `ntfs_index_lookup()` opens `$INDEX_ALLOCATION`, reads an MST-protected block with `ntfs_ib_read()`, records parent VCN and entry position arrays, and repeats until found or leaf insertion point.

Insertion through `ntfs_ie_add()` loops because index growth may change the tree. It first performs lookup to find an insertion point and reject duplicates. If the target node has room, it inserts and marks dirty. If root lacks room, `ntfs_ir_make_space()` either resizes resident root or re-parents root entries into a new allocation block. If an allocation block lacks room, `ntfs_ib_split()` chooses a median, allocates a new bitmap VCN, copies the tail to a new block, inserts the median into the parent, and may recursively split ancestors.

Deletion through `ntfs_index_rm()` handles leaf entries directly, internal entries by replacing with the successor from the right subtree, and single-entry leaf blocks by clearing bitmap bits and removing or reparenting parent entries. Root can be leafified when the large index collapses to an empty root child. `ntfs_index_remove()` wraps lookup and retry on `-EAGAIN`.

Traversal uses `ntfs_index_walk_down()` to descend to the leftmost leaf below a child entry, `ntfs_index_next()` to move to the next in-order entry, and `ntfs_index_walk_up()` to climb until a parent data entry remains.

## Dependencies

The file depends on NTFS collation helpers, attribute lookup/add/truncate/readall, fake index/bitmap attribute inodes from `inode.c`, attribute read/write helpers, mapping pair and attribute-list update functions, MST fixup helpers, MFT dirty marking, kernel slab/kv allocation, list utilities, and endian-safe NTFS layout structures.

## Integration points

`dir.c` uses lookup/traversal helpers for readdir and consistency validation. Directory creation/link/rename paths use `ntfs_index_add_filename()` and `ntfs_index_remove()` to maintain parent `$I30` indexes. `inode.c` uses `ntfs_index_lookup()` and dirty/write helpers from `ntfs_inode_sync_filename()` to update cached `$FILE_NAME` metadata in parent directories. `ea.c` includes `index.h` but does not materially depend on its internals in this subset.

## Risks

Index mutation is high risk: parent stacks are bounded by `MAX_PARENT_VCN`, VCN bitmap updates must match actual block writes, root reparenting can require attribute-list creation and moving records, and split rollback only partially clears newly allocated bitmap bits. The context free path writes dirty index blocks but does not surface write errors to callers. Several helper errors use `-EINVAL`, `-EIO`, or `-1` inconsistently. Traversal mutates context ownership between root and allocation blocks, so leaked or stale `actx`/`ib`/`ia_ni` fields can cause use-after-free or missed writes. Corrupt indexes with bad lengths, impossible VCNs, or child pointers in leaves must be rejected before memory movement.

## Test/build signals

Build coverage should include all exported index symbols and layout definitions. Runtime tests should exercise lookup hit/miss insertion positions; adding filenames to small resident indexes; root reparenting into `$INDEX_ALLOCATION`; block splitting at one and multiple levels; duplicate insertion rejection; removing leaf, internal, and final entries; traversal over root-only and multi-level trees; bitmap allocation/clear behavior; MST read/write validation; and corruption tests for malformed lengths, unsupported collation rules, negative VCNs, and bitmap/index-allocation mismatches.
