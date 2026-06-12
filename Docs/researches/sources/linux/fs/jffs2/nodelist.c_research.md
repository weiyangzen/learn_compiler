# Research: sources/linux/fs/jffs2/nodelist.c

## Purpose
Maintains JFFS2 in-memory node lists: directory entries, file fragment trees, inode cache hash chains, raw node refs, and eraseblock accounting for newly linked or dirty space.

## Important APIs/data structures
- `jffs2_add_fd_to_list()` inserts or replaces sorted directory entries and obsoletes older duplicates.
- `jffs2_add_full_dnode_to_inode()` inserts a data node into an inode's fragment tree.
- `jffs2_truncate_fragtree()`, `jffs2_lookup_node_frag()`, and `jffs2_kill_fragtree()` manage file range fragments.
- Inode cache helpers add, get, delete, state-change, and free inode caches.
- `jffs2_link_node_ref()` links a raw node ref to an eraseblock and optional inode cache while updating accounting.
- `jffs2_scan_dirty_space()` and `__jffs2_ref_totlen()` support scan/accounting logic.

## Control flow
Dirent insertion walks by name hash, replaces older same-name entries, and marks obsolete raw nodes as needed. Fragment insertion locates overlap in the rb-tree, inserts holes, splits existing fragments, obsoletes covered fragments, updates dnode fragment counts, and marks partially shared page nodes `REF_NORMAL`. Inode cache operations manipulate sorted hash buckets under `inocache_lock`. Raw node ref linking consumes a preallocated ref slot, appends it after the previous physical node, links it into the inode's raw chain, and moves bytes from free to unchecked/used/dirty accounting based on ref flags.

## Dependencies
- Uses Linux rbtrees, filesystem, MTD, CRC/page, scheduler, and kernel logging helpers.
- Depends on object allocation helpers from `malloc.c` and obsolete marking from node management.
- Shares structures and macros with `nodelist.h` and debug macros from `debug.h`.

## Integration points
- Write paths call into this file after writing raw dnodes/dirents.
- Readinode/build/scan paths use fragment and inode cache helpers to construct in-core state.
- GC and truncate rely on fragment tree behavior to know which raw nodes remain live.
- Erase/free paths use raw node refs and inode caches to release obsolete state.

## Risks
- Fragment tree overlap logic is subtle; incorrect split/obsolete handling can expose stale data or lose live data.
- Raw node refs encode flags in low address bits, so all physical offsets must remain four-byte aligned.
- `jffs2_link_node_ref()` expects physically sequential nodes within an eraseblock and will `BUG()` if accounting or free-space state is inconsistent.
- Inode cache deletion must respect transient `READING` and `CLEARING` states to avoid freeing objects still in use.

## Test/build signals
- Fragment-heavy overwrite, truncate, sparse file, and GC tests are essential.
- Directory duplicate-name and deletion-dirent tests validate `jffs2_add_fd_to_list()`.
- Debug sanity/paranoia checks and `TEST_TOTLEN` builds catch raw ref length/accounting regressions.
