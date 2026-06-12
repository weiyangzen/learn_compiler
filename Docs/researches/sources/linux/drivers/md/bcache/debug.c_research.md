# Research: sources/linux/drivers/md/bcache/debug.c

## Purpose
`debug.c` contains optional bcache verification and debugfs dumping support. With `CONFIG_BCACHE_DEBUG`, it compares in-memory btree/data contents against device reads. With `CONFIG_DEBUG_FS`, it exposes a cache-set key dump file under the global bcache debugfs directory.

## Important APIs/Data Structures
- Global `struct dentry *bcache_debug` holds the debugfs root.
- `bch_btree_verify()` rereads a btree node from disk and compares sorted on-disk contents to the in-memory btree node.
- `bch_data_verify()` rereads backing-device data into a temporary bio and compares it segment by segment to the supplied bio.
- `struct dump_iterator` stores a page-sized output buffer, byte count, cache set pointer, and `keybuf` state for debugfs reads.
- `bch_debug_init_cache_set()` creates a per-cache-set debugfs file when debugfs is enabled.
- `bch_debug_init()` and `bch_debug_exit()` create/remove the debugfs tree.

## Control Flow
- `bch_btree_verify()` exits unless verification knobs are enabled, serializes with the btree `io_mutex` and cache-set `verify_lock`, reads the btree node from cache media, parses it with `bch_btree_node_read_done()`, compares key counts and key data, dumps mismatches, then panics on verification failure.
- `bch_data_verify()` allocates a matching read bio for the backing device, maps fresh pages, submits synchronously, and compares each original bio segment with the reread segment.
- `bch_dump_open()` allocates and initializes a `dump_iterator`, starting scans from `KEY(0, 0, 0)`.
- `bch_dump_read()` first drains buffered text to userspace, then obtains the next key through `bch_keybuf_next_rescan()`, renders it with `bch_extent_to_text()`, and deletes the keybuf entry.
- `bch_dump_release()` frees the iterator; debugfs removal is recursive at module exit.

## Dependencies
- Internal headers: `bcache.h`, `btree.h`, `debug.h`, and `extents.h`.
- Uses btree parsing/verification helpers, key-buffer scanning, extent text formatting, and bcache bio mapping/allocation helpers.
- Kernel dependencies include debugfs, seq/user copy helpers, console locking, module/debug infrastructure, bios, and page mapping APIs.

## Integration Points
- Btree write paths call `bch_btree_verify()` after sorting compacts multiple sets into one, when debug verification is configured.
- Request read completion calls `bch_data_verify()` when a cached device has verification enabled and recovery constraints permit checking clean data.
- Cache-set creation calls `bch_debug_init_cache_set()` to expose key dumps for that set.
- `debug.h` compiles these calls to no-ops when debug features are disabled.

## Risks
- Verification performs synchronous IO and may panic on mismatch; it is intended for debug builds, not low-overhead production use.
- `bch_btree_verify()` assumes the cache-set verification scratch btree and on-disk buffer are correctly allocated and serialized.
- Debugfs dumping has a comment noting missing cache-set refcounting, so lifetime must be controlled by surrounding cache-set registration/shutdown.
- `bch_data_verify()` silently returns if allocation fails, leaving verification best-effort.

## Test/Build Signals
- `CONFIG_BCACHE_DEBUG` builds should compile verification paths and can detect btree/data divergence during IO tests.
- `CONFIG_DEBUG_FS` builds should expose readable `bcache-<uuid>` files under the bcache debugfs root.
- Useful runtime signals are printed bset dumps, verify failure panics, and `cache_set_err_on()` reports from data compare failures.
