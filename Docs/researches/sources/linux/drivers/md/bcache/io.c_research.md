# Research: sources/linux/drivers/md/bcache/io.c

## Purpose
`io.c` provides low-level bcache bio helpers for metadata bios with embedded `struct bkey` headers, cache/backing IO error accounting, congestion tracking, and common metadata bio completion.

## Important APIs/Data Structures
- `bch_bbio_alloc()` and `bch_bbio_free()` allocate/free `struct bbio` objects from the cache-set metadata bio mempool.
- `__bch_submit_bbio()` submits a prepared `bbio` using the embedded key's pointer offset.
- `bch_submit_bbio()` copies one pointer from a key into the embedded `bbio` key and submits it.
- `bch_count_backing_io_errors()` counts backing-device failures with readahead filtering.
- `bch_count_io_errors()` applies decayed cache-device error accounting and triggers cache-set errors when limits are exceeded.
- `bch_bbio_count_io_errors()` updates congestion and delegates cache IO error counting.
- `bch_bbio_endio()` combines error accounting, `bio_put()`, and `closure_put()`.

## Control Flow
- Metadata bio allocation initializes an inline bio sized for metadata bucket pages and returns the embedded bio.
- Submitting a `bbio` sets the sector and device from the copied bkey pointer, records submit time, then calls `closure_bio_submit()`.
- Backing-device errors ignore failed readahead, increment `dc->io_errors`, and either log an unrecoverable message or transition the cached device to error state.
- Cache-device error accounting periodically decays `ca->io_errors` based on `ca->set->error_decay`, then adds shifted error weight for real errors and compares against the error limit.
- Congestion accounting compares elapsed microseconds against read/write thresholds, updates `c->congested` and `congested_last_us`, and lets request code later decide bypass thresholds.
- Endio first updates accounting, then releases the bio and associated closure reference.

## Dependencies
- Internal headers: `bcache.h`, `bset.h`, and `debug.h`.
- Uses `struct bbio`, cache-set mempools, bcache closure submission, and bcache device error helpers.
- Kernel dependencies include block-layer bios, device assignment, atomics, local clock, and ratelimited logging.

## Integration Points
- `btree.c`, `journal.c`, `movinggc.c`, and `request.c` all use `bbio` helpers for metadata or cache-device IO.
- Request bypass policy reads congestion state updated here through `bch_get_congested()`.
- Cache-set/cached-device error handling paths are triggered by repeated IO failures counted here.

## Risks
- Correct closure ownership is critical: callers expect `bch_bbio_endio()` to drop the closure reference paired with submission.
- Congestion arithmetic uses signed deltas from microsecond timestamps and negative `congested` values; overflow or threshold mistakes can over-bypass or under-bypass cache IO.
- Readahead backing errors are intentionally ignored for device health, which avoids false positives but may hide repeated non-media failures.
- Metadata bios depend on embedded key pointer state being valid before submission.

## Test/Build Signals
- Build coverage comes from all bcache IO clients linking against these helpers.
- Runtime signals include cache/backing device error logs, cache-set error transitions, and congestion-induced bypass tracepoints in request handling.
- Tests should inject cache read/write errors, backing-device readahead failures, slow cache IO, and normal metadata bio completion.
