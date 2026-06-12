# Research: sources/linux/drivers/block/xen-blkback/blkback.c

## Purpose
`blkback.c` is the execution core of the Xen virtual block backend. It accepts frontend ring requests from guest domains, validates and translates them into Linux block I/O, maps guest grant references into backend memory, submits bios to the underlying block device, and posts responses back onto the Xen shared ring. It also manages per-ring worker threads, persistent grant caching, discard/flush semantics, and module lifecycle.

## Important APIs and data structures
- `struct xen_blkif_ring` is the main runtime context consumed here. The file uses its shared ring pointers, wait queues, free pending-request list, persistent grant trees, free page cache, stats, IRQ, and worker thread handle.
- `struct pending_req` tracks one frontend request after it has been accepted. It stores the request id, operation, segment metadata, mapped grant pages, bios, pending-completion count, and asynchronous grant-unmap work state.
- `struct persistent_gnt` is the cached mapping record for persistent grants. The file maintains these entries in an rb-tree and optionally purges them using an LRU-like sweep.
- `xen_blkif_schedule()` is the per-ring kernel thread loop. It waits for frontend work and free request slots, runs `do_block_io_op()`, handles late EOI logic, purges unused persistent grants, shrinks page caches, and prints stats.
- `dispatch_rw_block_io()`, `dispatch_discard_io()`, and `dispatch_other_io()` are the main operation dispatchers for read/write/flush-style I/O, discard/secure erase, and unsupported ops.
- `xen_blkbk_map()`/`xen_blkbk_unmap()` perform grant-table mapping and unmapping for guest pages, including persistent-grant reuse.
- `make_response()` is the response-path helper that writes `struct blkif_response` entries back to the guest ring and notifies the remote domain if required.

## Control flow
- Module initialization starts in `xen_blkif_init()`. It rejects non-Xen environments, clamps `xen_blkif_max_ring_order`, defaults `xenblk_max_queues`, and then initializes the backend interface and xenbus layers through `xen_blkif_interface_init()` and `xen_blkif_xenbus_init()`.
- Runtime execution is per-ring. An interrupt invokes `xen_blkif_be_int()`, which marks `waiting_reqs` and wakes the backend thread. The ring thread in `xen_blkif_schedule()` blocks on request availability and free pending-request slots before calling `do_block_io_op()`.
- `do_block_io_op()` loops through shared-ring requests using `__do_block_io_op()`. It copies the request from the ring according to negotiated frontend protocol (`native`, `x86_32`, or `x86_64`), advances request consumption, and dispatches by opcode.
- Read/write-style operations flow through `dispatch_rw_block_io()`. This routine validates segment counts and indirect descriptors, translates guest virtual-disk addresses to the backend block device with `xen_vbd_translate()`, enforces logical-block alignment, optionally drains outstanding I/O for barrier-style operations, maps guest grants, builds one or more bios, and submits them through `submit_bio()`.
- Completion of those bios calls `end_block_io_op()`, which funnels into `__end_block_io_op()`. Once the final bio finishes, the backend asynchronously unmaps grant references via `xen_blkbk_unmap_and_respond()`, then writes the frontend response and recycles the `pending_req`.
- Discard requests are handled synchronously in `dispatch_discard_io()` by translating the request, choosing secure erase or discard helpers, and directly posting a response.
- Unsupported operations return `BLKIF_RSP_EOPNOTSUPP` through `dispatch_other_io()`.
- Outside the main request path, `purge_persistent_gnt()` and `xen_blkbk_unmap_purged_grants()` reclaim persistent grant mappings when limits or timeouts require it.

## Dependencies
- Xen dependencies are fundamental: event channels/IRQs, grant tables, xenbus transactions, Xen ring macros, Xen page helpers, and hypervisor-specific late EOI behavior.
- The Linux block layer provides the target device interface (`submit_bio`, discard/secure erase helpers, block-size queries, plugs, bios, and request op codes).
- Memory-management support includes page caches for grant mappings, rb-trees and linked lists for persistent-grant bookkeeping, and per-request bio arrays.
- This file depends on structures and prototypes from `common.h`, especially `struct xen_blkif_ring`, `struct xen_blkif`, `struct pending_req`, and the ring protocol definitions.
- Module-level configuration comes from several parameters declared at the top of the file: `max_buffer_pages`, `max_persistent_grants`, `persistent_grant_unused_seconds`, `max_queues`, `max_ring_page_order`, and `log_stats`.

## Integration points
- The primary external integration is with Xen frontend guests over shared memory rings and event channels. `make_response()` and the protocol-specific request copy helpers encode that contract.
- The backend also integrates with xenbus through `xen_vbd_resize()`, `xen_blkbk_flush_diskcache()`, `xen_blkbk_barrier()`, `xen_blkbk_xenbus()`, and the init/exit calls into the xenbus layer.
- Underlying storage integration is via `struct xen_vbd`, which resolves guest requests onto a host `struct block_device` opened through `bdev_file`.
- Build integration comes from the `xen-blkback` module target declared in the local `Makefile`, which links this object with `xenbus.o`.

## Risks
- Grant mapping is the dominant risk area. Failures in persistent-grant reuse, async unmap completion, or page-cache accounting could leak mappings or return stale pages to future requests.
- Request translation is protocol-sensitive. The file supports native, x86_32, and x86_64 frontend request layouts; mistakes in translation or segment-count bounds could corrupt request parsing.
- The backend thread uses several wait queues and state flags (`waiting_reqs`, `inflight`, `drain`, `pending_free`). Ordering bugs here can stall the ring thread or break barrier/drain semantics.
- Error paths intentionally sleep and back off after failed request setup. Under sustained malformed or resource-starved traffic, this could reduce throughput noticeably.
- Persistent grant purging is single-thread-assumption-heavy except for `put_persistent_gnt()`. Changes to threading assumptions would need careful review around the “no locking needed” comments and atomic use.

## Test/build signals
- The file defines the module entry and exit points with `module_init(xen_blkif_init)` and `module_exit(xen_blkif_fini)`, plus `MODULE_DESCRIPTION`, `MODULE_LICENSE`, and `MODULE_ALIAS("xen-backend:vbd")`.
- Extensive module parameters expose runtime tunables and indicate the intended operational envelope: page-cache size, persistent-grant cap and timeout, queue count, ring order, and stats logging.
- The request path has many explicit sanity checks that act as negative test signals: ring overflow detection, invalid segment counts, misaligned I/O, out-of-range sectors, unsupported indirect ops, and grant-map failures all force immediate error responses.
- Statistics counters (`st_rd_req`, `st_wr_req`, `st_f_req`, `st_ds_req`, sector counters) and optional `log_stats` output provide runtime observability for the backend thread.
