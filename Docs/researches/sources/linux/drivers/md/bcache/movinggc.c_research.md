# Research: sources/linux/drivers/md/bcache/movinggc.c

## Purpose
`movinggc.c` implements bcache's moving/copying garbage collector. It identifies partially used buckets selected by GC, scans extents pointing into them, reads live data, rewrites it into new cache buckets, and replaces old btree keys.

## Important APIs/Data Structures
- `struct moving_io` bundles a closure, selected `keybuf_key`, `data_insert_op`, and inline `bbio` for one copy operation.
- `moving_pred()` selects keys whose available pointers refer to buckets with `GC_MOVE` set.
- `bch_moving_gc()` is the main moving-GC entry point.
- `bch_moving_init_cache_set()` initializes `c->moving_gc_keys` and the `moving_in_flight` semaphore.

## Control Flow
- `bch_moving_gc()` exits if copy GC is disabled, then under `bucket_lock` builds a heap of movable buckets that are non-metadata, partially used, unpinned, and nonempty.
- It tracks total sectors selected and trims the heap until selected live sectors fit the moving-GC reserve.
- Remaining heap buckets get `GC_MOVE` set, `moving_gc_keys.last_scanned` resets, and `read_moving()` starts key scanning/copying.
- `read_moving()` repeatedly obtains keys with `bch_keybuf_next_rescan()`, drops stale keys, allocates `moving_io`, initializes a read bio, allocates pages, limits concurrency with `moving_in_flight`, and launches closure-based read/write work.
- Read completion treats stale clean pointers as IO errors, then releases the bbio through common accounting.
- `write_moving()` prepares `data_insert_op` with `replace = true`, `replace_key` equal to the old key, dirty/checksum flags copied from the old extent, and calls `bch_data_insert()` to write and replace the btree key.
- Finish handling frees pages, traces replacement collisions, deletes the keybuf entry, releases the concurrency semaphore, and frees `moving_io`.

## Dependencies
- Internal headers: `bcache.h`, `btree.h`, `debug.h`, and `request.h`.
- Uses request-layer `struct data_insert_op` and `bch_data_insert()` to perform replacement writes.
- Uses btree key-buffer APIs from `btree.c`, cache bucket GC mark/sector helpers, heap helpers, bios, closures, semaphores, and tracepoints.

## Integration Points
- Full btree GC in `btree.c` calls `bch_moving_gc()` after mark/sweep accounting completes.
- Normal write paths call `bch_keybuf_check_overlapping(&c->moving_gc_keys, ...)` so writes overlapping moving-GC work can clear or detect queued movement.
- Cache-set init should call `bch_moving_init_cache_set()` before moving GC can run.

## Risks
- The file comments note that background writeback could stall indefinitely if moving GC errors.
- Replacement collisions are expected race signals and are traced, but failed replacements reduce moving-GC effectiveness.
- Copying clean data protects against stale pointer races by rechecking generation after read; dirty data has different semantics and must preserve writeback state.
- `moving_io` allocation includes variable bio vectors; allocation failure drops the selected key and continues.
- Concurrency is fixed at semaphore initialization and must balance copy throughput against cache pressure.

## Test/Build Signals
- Build coverage validates `data_insert_op` field use and key-buffer integration.
- Runtime tracepoints include `bcache_gc_copy` and `bcache_gc_copy_collision`.
- Functional tests should fill partially used buckets, run GC with moving GC enabled, verify old buckets become reclaimable, and exercise overlapping foreground writes.
