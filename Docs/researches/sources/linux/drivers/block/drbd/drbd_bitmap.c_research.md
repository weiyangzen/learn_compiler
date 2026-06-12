# Research: sources/linux/drivers/block/drbd/drbd_bitmap.c

## Purpose
`drbd_bitmap.c` manages DRBD’s replication bitmap: an in-memory and on-disk bitset that tracks which backend regions are out of sync. It handles allocation, resizing, locking, bit updates, asynchronous metadata I/O, and range queries used by resync and normal replication logic.

## Important APIs/data structures
- `struct drbd_bitmap` owns the bitmap page array, `bm_lock`, resize mutex, bit counters, capacity metadata, wait queue for page I/O serialization, and writeout hint bookkeeping.
- Allocation/lifecycle functions include `drbd_bm_init()`, `drbd_bm_resize()`, `drbd_bm_cleanup()`, `drbd_bm_read()`, `drbd_bm_write()`, `drbd_bm_write_all()`, `drbd_bm_write_lazy()`, and `drbd_bm_write_copy_pages()`.
- Locking helpers `drbd_bm_lock()` and `drbd_bm_unlock()` serialize resize and higher-level “don’t set/clear/test” modes.
- Bit manipulation/query APIs include `drbd_bm_set_bits()`, `drbd_bm_clear_bits()`, `_drbd_bm_set_bits()`, `drbd_bm_test_bit()`, `drbd_bm_count_bits()`, `drbd_bm_find_next()`, and `drbd_bm_e_weight()`.
- Asynchronous metadata I/O centers on `struct drbd_bm_aio_ctx`, `bm_page_io_async()`, `drbd_bm_endio()`, and `bm_rw()`.
- Page-private flags (`BM_PAGE_IO_LOCK`, `BM_PAGE_NEED_WRITEOUT`, `BM_PAGE_LAZY_WRITEOUT`, `BM_PAGE_HINT_WRITEOUT`, etc.) are critical internal state.

## Control flow
- Initialization with `drbd_bm_init()` allocates the bitmap container but not the bitmap pages. Actual page arrays are provisioned during `drbd_bm_resize()` based on backend capacity and metadata-device limits.
- `drbd_bm_resize()` calculates bit/word/page requirements, reallocates page arrays, preserves or initializes content, updates `bm_set`, clears surplus bits, and enforces that the requested bitmap fits into on-disk metadata space.
- Runtime bit updates generally take `bm_lock`, map the relevant page(s), mutate little-endian bits, update `bm_set`, and mark pages for normal or lazy writeout depending on whether bits were set or cleared.
- `bm_rw()` is the central bitmap I/O engine. It creates an async context, submits one bio per bitmap page (all pages, hinted pages, or lazily eligible pages), waits for completion, propagates metadata errors, and recounts bits after on-disk reads.
- `drbd_bm_read()`/`write()`/`write_hinted()` are thin wrappers over `bm_rw()` with different flags controlling copy-on-write behavior and page selection.
- Search helpers such as `drbd_bm_find_next()` and counting helpers such as `drbd_bm_count_bits()` support higher-level resync logic by scanning page-mapped bitmap content.

## Dependencies
- DRBD internal types and metadata geometry from `drbd_int.h`.
- Linux page, vmalloc, highmem, bio, and bitmap helpers.
- Kernel synchronization: spinlocks, mutexes, wait queues, krefs, atomics.
- Shared DRBD metadata infrastructure including `drbd_md_io_bio_set`, metadata page pools, `get_ldev*()` helpers, and fault injection.

## Integration points
- `drbd_actlog.c` depends on this file for hinted writeout, total out-of-sync weight, and per-extent bit updates during activity-log and resync processing.
- On-disk bitmap location is derived from `device->ldev->md` offsets, so attach/resize metadata layout changes flow directly into bitmap behavior.
- `drbd_debugfs.c` inspects pending bitmap I/O contexts and resync progress that originate here.
- Cross-node compatibility concerns appear explicitly in alignment and surplus-bit handling for 32-bit versus 64-bit peers.

## Risks
- The bitmap can be extremely large; the file explicitly discusses PiB-scale capacity and the memory pressure implied by many pages and page-pointer arrays.
- The page-private flag protocol is subtle. Regressions in dirty marking, I/O locking, or copy-page writeout could lose bitmap durability or create false sync state.
- Several operations are intentionally “inherently racy” outside higher-level locking. Callers must respect DRBD’s activity-log/resync locking contracts.
- Metadata-space exhaustion in `drbd_bm_resize()` returns `-ENOSPC`, which is safer than truncation but means attach/resize can fail late if metadata sizing is wrong.

## Test/build signals
- The file is rich in assertions and diagnostics: `BUG_ON`, `WARN_ON`, `drbd_err`, `drbd_warn`, `drbd_alert`, and informational recount/write timing logs.
- Fault injection explicitly covers bitmap allocation and metadata I/O failures, making negative-path testing a first-class concern.
- Successful builds depend on DRBD’s metadata pools, internal headers, and Kconfig-selected CRC/LRU support elsewhere in the subsystem.
