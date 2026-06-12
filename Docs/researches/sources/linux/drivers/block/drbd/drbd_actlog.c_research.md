# Research: sources/linux/drivers/block/drbd/drbd_actlog.c

## Purpose
`drbd_actlog.c` implements DRBD’s activity log and much of its resync-extent coordination. It persists recent write activity into metadata transactions, arbitrates application I/O versus resync I/O, and updates bitmap-related progress state.

## Important APIs/data structures
- `struct al_transaction_on_disk` is the 4 KiB on-disk activity-log transaction format, including magic, transaction number, checksum, update slots, and context ring state.
- Metadata buffer helpers `drbd_md_get_buffer()`, `drbd_md_put_buffer()`, and `drbd_md_sync_page_io()` serialize access to the metadata page and issue synchronous metadata I/O.
- Activity-log entry points are `drbd_al_begin_io_fastpath()`, `drbd_al_begin_io_prepare()`, `drbd_al_begin_io_commit()`, `drbd_al_begin_io()`, `drbd_al_begin_io_nonblock()`, and `drbd_al_complete_io()`.
- Transaction writers `__al_write_transaction()` and `al_write_transaction()` encode pending LRU-cache changes and persist them with checksums.
- Resync coordination is implemented through `drbd_rs_begin_io()`, `drbd_try_rs_begin_io()`, `drbd_rs_complete_io()`, `drbd_rs_cancel_all()`, and `drbd_rs_del_all()`.
- Internal structures and helpers rely heavily on `lc_*` LRU-cache APIs, `struct bm_extent`, `device->act_log`, `device->resync`, and `device->al_lock`.

## Control flow
- Metadata I/O first acquires the per-device metadata page with `drbd_md_get_buffer()`, then `drbd_md_sync_page_io()` builds a single-page bio and waits for completion or force-detach.
- Application write admission begins with `drbd_al_begin_io_*()`. The driver computes the affected AL extents from the request interval, blocks behind resync extents marked `BME_NO_WRITES`, and acquires/activates AL cache entries via `lc_get` or `lc_try_get`.
- If extent activation changes the activity-log state, `drbd_al_begin_io_commit()` serializes a transaction, possibly writes hinted bitmap pages first, persists the new AL transaction, and commits the LRU-cache state.
- Completion of application writes calls `drbd_al_complete_io()`, which drops AL extent references and wakes waiters.
- Resync and bitmap progress paths update cached per-extent counters with `update_rs_extent()` and `update_sync_bits()`, then schedule deferred on-disk bitmap updates or mark resync completion.
- Resync I/O admission uses a second LRU domain (`device->resync`) to lock larger resync extents against application writes while avoiding starvation and supporting throttling.

## Dependencies
- DRBD internals from `drbd_int.h`: device state, metadata layout, wait queues, work posting, fault insertion, and LRU-cache primitives.
- Block layer bio submission for metadata I/O.
- CRC support via `linux/crc32c.h` for the on-disk activity-log checksum.
- Kernel synchronization primitives: wait queues, atomic counters, RCU, spinlocks, and krefs.

## Integration points
- Directly coordinates with `drbd_bitmap.c` through `drbd_bm_mark_for_writeout()`, `drbd_bm_write_hinted()`, bit-setting/clearing helpers, and total-weight tracking.
- Uses DRBD metadata geometry from `device->ldev->md` to map transaction numbers onto striped on-disk AL sectors.
- Connects to the DRBD state machine by forcing detach on metadata timeouts and by posting `RS_PROGRESS`/`RS_DONE` work when bitmap progress advances.
- Debugfs consumers in `drbd_debugfs.c` read the activity-log and resync LRU state maintained here.

## Risks
- The file contains subtle concurrency protocols between application I/O, resync I/O, metadata I/O, and LRU-cache transitions. Lock ordering or wakeup regressions would be hard to diagnose.
- Metadata write failures are escalated into force-detach or metadata I/O errors; partial persistence risks split-brain or resync churn if mishandled.
- Nonblocking admission paths (`drbd_al_begin_io_nonblock()`, `drbd_try_rs_begin_io()`) encode starvation and retry behavior that depends on precise flag transitions.
- Several paths rely on assumptions about extent sizing relationships (`AL_EXTENT_SHIFT`, bitmap geometry, page size), including a compile-time `#error` guard.

## Test/build signals
- The code contains many `D_ASSERT`, `BUG_ON`, `drbd_warn`, `drbd_err`, and `drbd_alert` checks, indicating strong reliance on runtime invariants rather than dedicated unit tests.
- Fault-injection hooks (`drbd_insert_fault`) cover metadata read/write failures and are the primary explicit test surface.
- Successful builds require the DRBD internal headers and CRC/LRU support selected by Kconfig.
