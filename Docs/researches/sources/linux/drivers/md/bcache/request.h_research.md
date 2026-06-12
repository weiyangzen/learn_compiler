# Research: sources/linux/drivers/md/bcache/request.h

## Purpose
`request.h` declares the shared request-layer data insertion operation and public entry points for cached-device and flash-device bio submission.

## Important APIs/Data Structures
- `struct data_insert_op` carries closure state, cache set, bio, workqueue, inode/device id, write point, priority, status, packed flags, keylist of insertions, and optional replacement key.
- Flags include `bypass`, `writeback`, `flush_journal`, `csum`, `replace`, `replace_collision`, and `insert_data_done`.
- Declares `bch_get_congested()` for congestion-based bypass decisions.
- Declares `CLOSURE_CALLBACK(bch_data_insert)` as the shared cache insertion engine.
- Declares initialization and bio submission functions for cached devices and flash-only devices.
- Exposes `bch_search_cache` allocation cache.

## Control Flow
- The header does not implement logic, but `data_insert_op` fields drive insertion flow in `request.c`: write data or invalidate, journal keys, insert into btree, handle replacement collisions, and report status.
- Device init functions install cache-miss and ioctl callbacks into `struct bcache_device`.

## Dependencies
- Requires closure types, `struct cache_set`, `struct bio`, `struct workqueue_struct`, `struct keylist`, `BKEY_PADDED`, and block status types from surrounding kernel/bcache headers.
- `bch_data_insert` is also used outside request submission by moving GC.

## Integration Points
- `movinggc.c` fills `data_insert_op` directly for replacement copies.
- `request.c` implements all declared functions and owns `bch_search_cache`.
- Cached-device setup code calls `bch_cached_dev_request_init()`; flash-volume setup calls `bch_flash_dev_request_init()`.
- Other request policy code can query `bch_get_congested()`.

## Risks
- The packed flag union exposes fields that must remain initialized before use; `search_alloc()` and moving-GC setup must zero or set all relevant fields.
- External users of `data_insert_op` must respect bio reference ownership and closure lifetime expected by `bch_data_insert()`.
- Replacement semantics are not journaled in the same way as normal insertions, so `replace` users must understand btree/GC ordering constraints.

## Test/Build Signals
- Compile coverage validates `data_insert_op` field use in request and moving-GC code.
- Runtime tests for cache writes, cache misses, writeback, and moving GC exercise the callback and flag combinations declared here.
