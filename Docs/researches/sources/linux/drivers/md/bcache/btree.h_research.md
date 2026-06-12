# Research: sources/linux/drivers/md/bcache/btree.h

## Purpose
`btree.h` declares bcache's btree node structures, traversal macros, operation state, check-thread state, exported btree/GC APIs, and key-buffer interfaces. It is the shared contract used by request handling, journaling, writeback, moving GC, debugfs dumping, and cache-set setup.

## Important APIs/Data Structures
- `struct btree_write` tracks the journal pin and priority-blocking count attached to one outstanding btree write buffer.
- `struct btree` represents a cached btree node: hash linkage, padded key, sequence counter, rwsem, parent/cache-set pointers, write lock, flags, on-disk bset state, `struct btree_keys`, closure/bio IO state, delayed work, and two alternating `btree_write` records.
- `enum btree_flags` defines `io_error`, `dirty`, `write_idx`, and `journal_flush` bits; generated inline helpers read/set these bits.
- `struct btree_op` carries recursive traversal wait state, write-lock level, and insertion-collision reporting.
- `struct btree_check_state` and `struct btree_check_info` coordinate multi-threaded startup btree checks.
- Declares map callback types `btree_map_nodes_fn`, `btree_map_keys_fn`, and `keybuf_pred_fn`.

## Control Flow
- Inline helpers expose current/previous write slots by toggling `BTREE_NODE_write_idx`.
- `rw_lock()` and `rw_unlock()` wrap node read/write lock operations and increment the node `seq` around write operations so lock upgrades can detect concurrent changes.
- `bcache_btree()` fetches and locks a child node, invokes a `bch_btree_*` recursive function, then unlocks the child.
- `bcache_btree_root()` repeatedly locks the current root, invokes a root-level recursive function, handles `-EINTR` by scheduling and retrying, and releases cannibalize state before each retry.
- Map helpers select all nodes or only leaf nodes and define the `MAP_DONE`, `MAP_CONTINUE`, and `MAP_END_KEY` conventions used by traversal clients.

## Dependencies
- Includes `bset.h` for `struct btree_keys`, bset helpers, and key operations.
- Includes `debug.h` because traversal and key operations may use debug checks.
- Refers to types defined elsewhere in bcache such as `struct cache_set`, `struct keylist`, `struct gc_stat`, `struct keybuf`, and `struct keybuf_key`.
- Uses kernel synchronization types: `rw_semaphore`, `mutex`, `semaphore`, `closure`, wait queue entries, delayed work, hlist/list nodes, and bios.

## Integration Points
- `request.c` uses `bch_btree_insert()`, `bch_btree_insert_check_key()`, and map-key traversal for cache lookup and miss replacement checks.
- `journal.c` depends on btree insertion, root metadata journaling, and btree write journal-pin release semantics.
- `movinggc.c` and writeback code use key-buffer APIs to scan candidate extents and detect overlapping in-flight work.
- `debug.c` uses key-buffer APIs and btree verification declarations.
- Cache-set init/teardown calls btree cache, GC, and btree IO workqueue entry points declared here.

## Risks
- The traversal macros hide locking, retry, and root-stability behavior; misuse can cause deadlocks or stale-node access.
- `op->lock` controls where write locks begin; incorrect values can cause failed upgrades, excessive retries, or unsafe splits.
- The write-index double buffer assumes only the expected write slot owns a journal pin at completion.
- Header declarations expose internals broadly, so changes to `struct btree` layout or flag semantics affect many bcache subsystems.

## Test/Build Signals
- Compilation with bcache enabled validates all callback prototypes and macro expansions across request, journal, GC, and debug code.
- Lockdep builds exercise the lock-level subclassing behavior used with `rw_lock()`.
- Runtime validation comes from btree traversal clients: cache reads, cache insertions, GC scans, debugfs dumps, moving GC, and writeback overlap checks.
