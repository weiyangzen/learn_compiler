# Research: sources/linux/drivers/md/dm-io.c

## Purpose

This file implements Device Mapper's low-level `dm_io()` helper. It submits synchronous or asynchronous block I/O to one or more `dm_io_region` destinations using caller-provided memory backed by page lists, bios, vmalloc memory, or linear kernel memory, and reports per-region failures through error bits.

## Important APIs/Data Structures

- `struct dm_io_client` owns a mempool for `struct io` objects and a bioset for bios allocated during dispatch.
- `struct io` tracks aggregate completion state: error bits, in-flight bio count, client pointer, callback, callback context, and optional VMA invalidation state.
- `struct dpages` abstracts the source or destination memory iterator. Its `get_page()` and `next_page()` callbacks are specialized for `DM_IO_PAGE_LIST`, `DM_IO_BIO`, `DM_IO_VMA`, and `DM_IO_KMEM`.
- Public APIs are `dm_io_client_create()`, `dm_io_client_destroy()`, and `dm_io()`, with init/exit helpers `dm_io_init()` and `dm_io_exit()` for the slab cache.
- `store_io_and_region_in_bio()` packs a region number into the low bits of an aligned `struct io *`; `retrieve_io_and_region_from_bio()` unpacks it in `endio()`.

## Control Flow

- Clients allocate a `dm_io_client`, which initializes a slab-backed mempool sized from DM reserved bio-based I/O and a bioset with bvec support.
- `dm_io()` validates that multi-region operations are writes, initializes a `dpages` iterator based on `io_req->mem.type`, then chooses synchronous or asynchronous execution based on whether `io_req->notify.fn` is set.
- `async_io()` allocates an `io` tracker from the mempool, initializes a reference count of one, copies VMA invalidation data from `dpages`, and calls `dispatch_io()`.
- `dispatch_io()` iterates all regions. It rewinds the `dpages` iterator for each region so multi-destination writes use the same memory contents, dispatches non-empty regions or explicit flushes, then drops the initial reference.
- `do_region()` allocates one or more bios for a region, handles discard and write-zeroes maximum-sector limits, fills bios with pages for normal I/O, stores the aggregate `io` pointer plus region number, increments the in-flight count, and submits each bio.
- `endio()` zero-fills failed reads, releases the bio, records any error bit for its region, decrements the aggregate count, and invokes the final callback when all bios are done.
- `sync_io()` wraps the async path with a completion and returns `-EIO` if any region error bit was set.

## Dependencies

- Linux block APIs provide bios, request operations, biosets, queue limits, discard/write-zeroes limits, read zero-fill behavior, and `submit_bio()`.
- Linux memory APIs provide mempools, slab cache, `vmalloc_to_page()`, `virt_to_page()`, VMA flush/invalidate helpers, and page-list based I/O.
- Device Mapper core provides reserved I/O sizing and logging macros.
- UAPI-facing `linux/dm-io.h` defines `struct dm_io_request`, `struct dm_io_region`, memory type constants, and callback types.

## Integration Points

- Other DM components use `dm_io()` for metadata and data movement where they need explicit memory buffers and completion callbacks. In this work item, `dm-integrity.c` uses it for superblock, metadata, journal, and recalculation I/O, and `dm-kcopyd.c` uses it to implement copy/zero jobs.
- Multi-region writes allow a single source buffer to be written to multiple destinations, which is central to copy/mirror-style helpers.
- VMA-backed reads are cache-coherency aware: `dp_init()` flushes the kernel vmap range before I/O and invalidates it after completion.
- The exported client APIs let higher-level DM code own allocation pools for reclaim-safe I/O paths.

## Risks

- `struct io` alignment is part of the private encoding scheme for region numbers. If alignment or `DM_IO_MAX_REGIONS` assumptions change, `bi_private` decoding can break.
- Multi-region non-write I/O is rejected because one memory iterator cannot safely receive multiple read results.
- Error reporting is per region, not per bio. Callers needing detailed failure offsets must add their own tracking.
- Discard and write-zeroes support depends on lower-device limits. Unsupported operations complete with `BLK_STS_NOTSUPP`.
- VMA memory needs explicit flush/invalidate handling; missing it can produce stale CPU mappings after reads.

## Test/Build Signals

- Build signal: `dm_io_init()` must create the `io` cache before clients are created, and `dm_io_exit()` must destroy it during DM teardown.
- Functional tests should cover sync and async requests, all memory types, multi-region writes, zero-length flushes, discard/write-zeroes rejection, partial bio splitting, and failed read zero-fill.
- Runtime diagnostics include `DMCRIT` and `BUG()` if a `struct io` pointer is not aligned as required, warnings for invalid multi-region reads, and region error bits returned through callbacks or synchronous `sync_error_bits`.
