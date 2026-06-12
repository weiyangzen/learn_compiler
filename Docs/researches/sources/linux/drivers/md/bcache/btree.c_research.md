# Research: sources/linux/drivers/md/bcache/btree.c

## Purpose
`btree.c` implements bcache's in-memory and on-disk btree node lifecycle, lookup traversal, insertion and splitting, garbage collection marking/coalescing, startup btree checking, and reusable key-buffer scans. It is the central index manager for cache extents and metadata pointers.

## Important APIs/Data Structures
- Exports node IO and lifecycle functions such as `bch_btree_node_read_done()`, `__bch_btree_node_write()`, `bch_btree_node_write()`, `bch_btree_node_get()`, `__bch_btree_node_alloc()`, `bch_btree_set_root()`, `bch_btree_insert()`, `bch_btree_check()`, `bch_gc_thread_start()`, `bch_initial_gc_finish()`, `bch_initial_mark_key()`, and `bch_update_bucket_in_use()`.
- Uses `struct btree` from `btree.h` as a cached btree node with a key, level, `btree_keys`, lock state, write state, delayed write work, and bio metadata.
- Uses `struct btree_op` to carry recursion lock intent, wait state, and insertion collision state through `bcache_btree_root()`/`bcache_btree()` macro-driven traversal.
- Maintains a memory-cache allocator around `c->btree_cache`, `c->btree_cache_freeable`, `c->btree_cache_freed`, `c->bucket_hash`, and the shrinker callbacks `bch_mca_scan()`/`bch_mca_count()`.
- Provides key-buffer utilities `bch_keybuf_init()`, `bch_refill_keybuf()`, `bch_keybuf_next_rescan()`, `bch_keybuf_check_overlapping()`, and `bch_keybuf_del()` for writeback and moving GC scans.

## Control Flow
- Btree node reads allocate a metadata `bbio`, submit a read via `bch_submit_bbio()`, validate bset magic/version/checksum/size in `bch_btree_node_read_done()`, then sort/fix the loaded key sets.
- Btree writes serialize through `write_lock` and `io_mutex`, checksum the last bset, submit FUA metadata writes, complete journal pins and priority-blocked counts, and schedule delayed follow-up writes when the node remains dirty.
- `bch_btree_node_get()` first looks in the RCU hash cache, allocates and reads a node on miss, locks it read or write according to traversal needs, verifies hash stability, and prefetches bset search structures.
- `bch_btree_insert()` maps leaf nodes from the start key, inserts keys into available space, upgrades lock depth or returns retry codes when splitting is required, and delegates full nodes to `btree_split()`.
- `btree_split()` allocates replacement nodes, either compacts or splits key data, may create a new root, writes new nodes, inserts parent pointers, and frees the old node using generation-bump freeing keys.
- GC starts by clearing marks on unpinned buckets, traverses the btree under write locks, marks live metadata/data buckets, rewrites stale or sparse nodes, coalesces adjacent underfull nodes, flushes dirty leaves, finishes bucket accounting, wakes allocators, and then invokes moving GC.
- Startup checking marks root keys and, for non-leaf roots, spawns bounded checking threads that partition root child pointers and recurse into subtrees.

## Dependencies
- Internal bcache headers: `bcache.h`, `btree.h`, `debug.h`, and `extents.h`.
- Relies heavily on bset/key helpers from included headers: `bch_btree_keys_alloc()`, `bch_btree_sort*()`, `bch_btree_insert_key()`, key comparison/cutting macros, `bch_keylist_*()`, and bucket allocation/free helpers.
- Uses journal integration through `bch_journal_meta()` and journal pin references stored in `struct btree_write`.
- Uses kernel primitives: workqueues, shrinkers, kthreads, rw semaphores, mutexes, closures, bios, RCU hlist traversal, wait queues, and tracepoints.

## Integration Points
- Request insertion (`request.c`) journals and calls `bch_btree_insert()` to index cache data or invalidations.
- Journal replay (`journal.c`) reinserts replayed keys through `bch_btree_insert()` and relies on btree writes to release journal pins.
- Moving GC and writeback consume key-buffer scans built on `bch_btree_map_keys()`.
- Extent and btree pointer behavior is supplied through `bch_extent_keys_ops` and `bch_btree_keys_ops` from `extents.c`.
- Cache-set registration/startup calls btree cache allocation, btree checking, initial GC finish, and GC thread start; shutdown calls `bch_btree_cache_free()` and `bch_btree_exit()`.

## Risks
- Lock ordering is complex: root recursion, per-node rwsem, `write_lock`, `io_mutex`, `bucket_lock`, and the cannibalize pseudo-lock must stay coordinated to avoid deadlocks.
- Btree split and GC rewrite paths depend on reserve buckets; reserve accounting failures can stall insert forward progress.
- Journal pin handling is fragile: leaf dirty state must retain the oldest relevant journal pin until a node write completes.
- `current->bio_list` contexts must not trigger operations that may block or split in unsafe ways; several paths return `-EAGAIN` or force lock upgrades.
- GC coalescing and replacement invalidate iterators and intentionally return `-EINTR`; callers must restart correctly.
- On-disk format validation failure sets cache-set errors, so checksum/magic/key-boundary logic is safety-critical.

## Test/Build Signals
- Build coverage requires kernel compilation with bcache enabled; debug paths expand with `CONFIG_BCACHE_DEBUG` and lockdep code with `CONFIG_PROVE_LOCKING`.
- Runtime signals include tracepoints `bcache_btree_read`, `bcache_btree_write`, `bcache_btree_node_split`, `bcache_gc_start`, and `bcache_gc_end`.
- Error signals include cache-set errors for bad btree headers, checksum failures, IO errors, failed splits, and GC warnings.
- Functional validation should exercise cache misses/writes, journal replay, btree split growth, root replacement, shrinker reclaim, GC, moving GC, and startup btree check.
