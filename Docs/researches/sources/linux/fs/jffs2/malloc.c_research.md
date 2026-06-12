# Research: sources/linux/fs/jffs2/malloc.c

## Purpose
Owns JFFS2 slab cache creation/destruction and typed allocation/free helpers for core in-memory objects.

## Important APIs/data structures
- `jffs2_create_slab_caches()` creates caches for full dnodes, raw dirents, raw inodes, temporary dnode info, raw node ref blocks, node fragments, inode caches, and optional xattr objects.
- `jffs2_destroy_slab_caches()` tears those caches down.
- Alloc/free pairs exist for full dirents, full dnodes, raw dirents, raw inodes, tmp dnode info, refblocks, node frags, inode caches, and optional xattr datum/ref.
- `jffs2_prealloc_raw_node_refs()` reserves raw node ref slots in an eraseblock's linked refblock chain.

## Control flow
Cache creation proceeds in dependency order and jumps to common cleanup on the first failure. Allocation helpers wrap `kmem_cache_alloc()`, `kmem_cache_zalloc()`, or `kmalloc()` and emit memory debug messages. Refblock allocation initializes usable slots as `REF_EMPTY_NODE` and the sentinel slot as `REF_LINK_NODE`. Preallocation walks from `jeb->last_node`, allocates linked refblocks as needed, counts empty slots, and records `jeb->allocated_refs`.

## Dependencies
- Uses Linux slab/cache APIs and JFFS2 object definitions from `nodelist.h`.
- Optional xattr caches depend on `CONFIG_JFFS2_FS_XATTR`.
- Memory debug messages depend on `dbg_memalloc()` from `debug.h`.

## Integration points
- Module/superblock setup calls cache creation before mounting filesystems.
- Write, readinode, scan, nodelist, erase, and GC paths use these typed allocators.
- `jffs2_link_node_ref()` assumes raw node refs were preallocated through this file.

## Risks
- Refblock chains use a sentinel entry, so off-by-one mistakes can corrupt raw ref traversal.
- Cache destruction assumes no live objects remain; teardown ordering must follow filesystem unmount/module exit.
- `jffs2_alloc_full_dirent()` uses variable-sized `kmalloc()` rather than a slab cache, so callers must pass correct name size and free with `kfree()`.
- `jeb->allocated_refs` must accurately track reservations or later `BUG_ON(!jeb->allocated_refs)` will fire.

## Test/build signals
- Build with and without xattr support.
- Mount/unmount leak checks and slab debugging should show balanced allocation/free pairs.
- Write and scan tests that allocate many raw node refs exercise refblock chaining.
