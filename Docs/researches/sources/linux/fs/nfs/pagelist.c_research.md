# Research: sources/linux/fs/nfs/pagelist.c

## Purpose

`pagelist.c` implements the generic NFS read/write request page-list machinery. Its main job is to allocate and lifetime-manage `struct nfs_page` requests, group/split page requests, coalesce compatible requests into pageio descriptors, build `struct nfs_pgio_header` RPC payloads, submit asynchronous PGIO tasks, handle retries/resends, and clean up descriptor mirroring. It is the common substrate used by both ordinary NFS read/write paths and pNFS layout drivers.

## Important APIs/Data Structures

- `nfs_page_cachep` is the slab cache for `struct nfs_page`.
- `struct nfs_page_iter_page` walks the pages covered by a possibly multi-page NFS request.
- Page-group helpers include `nfs_page_group_lock()`, `nfs_page_group_unlock()`, `nfs_page_group_sync_on_bit_locked()`, and `nfs_page_group_sync_on_bit()`.
- Request creation/lifetime APIs include `nfs_page_create_from_page()`, `nfs_page_create_from_folio()`, `nfs_unlock_request()`, `nfs_unlock_and_release_request()`, `nfs_free_request()`, and `nfs_release_request()`.
- PGIO setup/submission APIs include `nfs_pgheader_init()`, `nfs_set_pgio_error()`, `nfs_pgio_header_alloc()`, `nfs_pgio_header_free()`, `nfs_initiate_pgio()`, `nfs_generic_pgio()`, and `nfs_pageio_resend()`.
- Descriptor APIs include `nfs_pageio_init()`, `nfs_pageio_add_request()`, `nfs_pageio_complete()`, `nfs_pageio_cond_complete()`, and `nfs_pageio_stop_mirroring()`.
- Exported operation tables are `nfs_pgio_rw_ops` and the internal `nfs_pgio_common_ops`.

## Control Flow

The normal request path starts with `nfs_page_create_from_page()` or `nfs_page_create_from_folio()`, which allocate an `nfs_page`, attach page/folio and lock context references, and initialize a page group. Callers add requests to an initialized `nfs_pageio_descriptor` through `nfs_pageio_add_request()`. That function configures mirroring via `pg_get_mirror_count`, duplicates requests for additional mirrors, and calls `__nfs_pageio_add_request()` for each mirror.

`__nfs_pageio_add_request()` locks the page group, tries to append the request through `nfs_pageio_do_add_request()`, and splits the request into subrequests when only a prefix can be coalesced. If a request cannot fit, it submits the current list with `nfs_pageio_doio()`, handles recoalescing requests when lower layers ask for it, and retries. Coalescing requires matching open context, compatible byte-range lock ownership, contiguous file/page offsets, and success from the descriptor's `pg_test` op, commonly `nfs_generic_pg_test()`.

When a list is ready, `nfs_generic_pg_pgios()` allocates a header, initializes it with `nfs_pgheader_init()`, and calls `nfs_generic_pgio()`. `nfs_generic_pgio()` moves requests from the descriptor list to the header, builds a unique page vector, sets stable-write behavior, and prepares RPC arguments. `nfs_initiate_pgio()` then lets read/write ops customize the RPC task and either runs local I/O or queues an async RPC task. Completion flows through `nfs_pgio_result()` and `nfs_pgio_release()`, then into the descriptor's completion ops.

## Dependencies

The file depends on Linux memory allocation, page/folio, file locking, SunRPC, NFS protocol, and NFS page APIs. Local dependencies are `internal.h`, `pnfs.h`, `nfstrace.h`, and `fscache.h`. It calls into protocol operations through `NFS_PROTO(inode)->pgio_rpc_prepare`, read/write operation hooks in `struct nfs_rw_ops`, descriptor hooks in `struct nfs_pageio_ops`, completion hooks in `struct nfs_pgio_completion_ops`, local I/O helpers such as `nfs_local_open_fh()` and `nfs_local_doio()`, and pNFS-aware mirror callbacks supplied through descriptor ops.

## Integration Points

This file is the bridge between page-cache writeback/readaround and RPC submission. pNFS integrates through `pnfs.h` and descriptor callbacks: layout-aware read/write ops can supply `pg_init`, `pg_test`, `pg_doio`, `pg_cleanup`, mirror selection, and mirror-count behavior. Error paths call completion cleanup and set `NFS_IOHDR_REDO`, letting pNFS or MDS resend paths requeue the original pages. `nfstrace.h` integration provides `trace_nfs_pgio_error()` when a header's valid byte range is truncated by an error.

## Risks

The main risks are lifetime and concurrency errors. Page groups rely on `PG_HEADLOCK`, `PG_TEARDOWN`, krefs, and head/subrequest references; incorrect splitting or cleanup can leak requests or free a head while subrequests still exist. Coalescing must respect open contexts, lockowners, page contiguity, folio boundaries, and RPC page-array allocation limits. Mirroring duplicates requests and can leave partial mirror state on allocation or add failures, so `nfs_pageio_error_cleanup()` and mirror cleanup must run consistently. `nfs_generic_pgio()` verifies page-vector length with a `WARN_ON_ONCE`; a mismatch there indicates serious accounting corruption. Stable-write flags and commit-info decisions also affect data durability.

## Test/Build Signals

Build signals are successful compilation of exported symbols used by NFS read/write and pNFS modules. Runtime signals include successful NFS read/writeback over ordinary MDS paths, no warnings from page-vector accounting or page-group teardown, correct resend behavior after injected PGIO errors, and successful pNFS mirror operation when a layout driver requests multiple mirrors. Tracepoints such as `nfs_pgio_error`, `nfs_initiate_read`, and `nfs_initiate_write` help validate offsets, counts, and retry status.
