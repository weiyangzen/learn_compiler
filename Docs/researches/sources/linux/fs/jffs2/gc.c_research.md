# Research: sources/linux/fs/jffs2/gc.c

## Purpose
Implements the JFFS2 garbage collection pass that validates unchecked nodes, selects eraseblocks, relocates live nodes, handles xattrs, and queues fully obsolete blocks for erase.

## Important APIs/data structures
- `jffs2_garbage_collect_pass()` is the public single-step GC driver.
- `jffs2_find_gc_block()` selects a block from bad-used, erasable, very-dirty, dirty, clean, or write-buffer-pending lists.
- Live-node handlers include pristine copy, metadata rewrite, dirent rewrite, deletion-dirent handling, hole rewrite, and dnode rewrite.
- Uses `struct jffs2_eraseblock`, `struct jffs2_raw_node_ref`, `struct jffs2_inode_cache`, `struct jffs2_inode_info`, fragment trees, and raw inode/dirent nodes.

## Control flow
The pass first takes `alloc_sem`. If unchecked space remains, it walks inode cache buckets, triggers CRC checking for one unchecked inode, and returns. It then services pending erases if possible. If no GC block is active, it selects one under `erase_completion_lock`. Obsolete refs are skipped. Inode-less nodes are either copied if pristine-compatible or marked obsolete. Xattr nodes route to xattr GC. Inode nodes trade from erase lock to inode cache lock, choose pristine copy for checked-absent pristine nodes when possible, otherwise fetch the inode and call `jffs2_garbage_collect_live()`. Live GC locates the raw ref in metadata, fragtree, or dirent lists and rewrites the appropriate replacement node. Once a block has no used bytes, it is moved to `erase_pending_list`.

## Dependencies
- Uses Linux MTD, pagecache/folio, CRC, stat, slab, scheduling, and compiler helpers.
- Depends on compression via `jffs2_compress()`, read/write helpers, nodelist manipulation, xattr GC, erase scheduling, and write-buffer flushing.
- Uses debug/accounting helpers from `debug.h`.

## Integration points
- Called by the background GC thread and by allocation paths that need space.
- Cooperates with `erase.c` by queuing empty blocks and invoking `jffs2_erase_pending_blocks()`.
- Rewrites nodes through the same write path used by normal filesystem updates, preserving raw node formats.
- Reads pagecache data through `__jffs2_read_folio()` to rebuild data nodes.

## Risks
- Locking is complex: `alloc_sem`, `erase_completion_lock`, `inocache_lock`, inode `f->sem`, and folio locks are acquired/released in carefully documented orders.
- If GC does not dirty or obsolete the current raw node, the pass reports `-ENOSPC`, indicating a serious GC logic failure.
- Pristine copy falls back with `-EBADFD` when a node cannot fit or fails validation; callers must correctly switch to slower rewrite paths.
- Deletion dirents on media that cannot mark obsolete may need to be preserved to continue hiding older real dirents.

## Test/build signals
- Long-running create/delete/write workloads under low free-space conditions exercise block selection and relocation.
- Tests should include pristine nodes, partial-page fragments, sparse holes, deletion dirents, xattrs, and write-buffer media.
- Runtime signals include GC warnings, accounting sanity failures, and progress failures returning `-ENOSPC` or `-EIO`.
