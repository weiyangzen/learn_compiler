# Research: sources/linux/fs/nfs/pnfs.c

## Purpose

`pnfs.c` implements the core pNFS client layout manager. It registers layout drivers, chooses a layout driver for an NFS server, owns per-inode layout headers and segments, drives LAYOUTGET/LAYOUTRETURN/LAYOUTCOMMIT, routes read/write pageio through pNFS or back to the metadata server, handles layout recalls and reboot recovery, and reports layout statistics for NFSv4.2.

## Important APIs/Data Structures

- Global layout-driver registry: `pnfs_modules_tbl`, protected by `pnfs_spinlock`, with public registration APIs `pnfs_register_layoutdriver()` and `pnfs_unregister_layoutdriver()`.
- Server setup APIs: `set_pnfs_layoutdriver()`, `unset_pnfs_layoutdriver()`, `pnfs_find_layoutdriver()`, and `pnfs_put_layoutdriver()`.
- Layout header and segment lifecycle: `pnfs_get_layout_hdr()`, `pnfs_put_layout_hdr()`, `pnfs_put_lseg()`, `pnfs_free_lseg_list()`, `pnfs_destroy_layout()`, and `pnfs_destroy_layout_final()`.
- State invalidation/return APIs: `pnfs_mark_layout_stateid_invalid()`, `pnfs_mark_matching_lsegs_invalid()`, `pnfs_mark_matching_lsegs_return()`, `pnfs_layoutreturn_retry_later()`, `pnfs_layoutreturn_free_lsegs()`, `_pnfs_return_layout()`, and `pnfs_commit_and_return_layout()`.
- Layout acquisition: `pnfs_update_layout()`, `pnfs_layout_process()`, `pnfs_lgopen_prepare()`, `pnfs_parse_lgopen()`, and `nfs4_lgopen_release()`.
- Pageio hooks: `pnfs_generic_pg_init_read()`, `pnfs_generic_pg_init_write()`, `pnfs_generic_pg_test()`, `pnfs_generic_pg_readpages()`, `pnfs_generic_pg_writepages()`, and `pnfs_generic_pg_cleanup()`.
- Commit/stat APIs: `pnfs_set_layoutcommit()`, `pnfs_cleanup_layoutcommit()`, `pnfs_layoutcommit_inode()`, `pnfs_generic_sync()`, `pnfs_mdsthreshold_alloc()`, and `pnfs_report_layoutstat()`.

## Control Flow

Mount/server setup begins in `set_pnfs_layoutdriver()`. It sorts server-advertised layout types by local preference, locates or autoloads a matching layout-driver module, calls its `set_layoutdriver()` hook, stores it in `server->pnfs_curr_ld`, and increments the MDS count. Unset reverses that and purges device IDs when the last MDS reference leaves.

The read/write fast path enters through `pnfs_generic_pg_init_read()` or `pnfs_generic_pg_init_write()`. These functions check whether the current descriptor layout segment still intersects the request. If not, they call `pnfs_update_layout()`. `pnfs_update_layout()` verifies pNFS is enabled, applies metadata-server threshold hints, recovers expired leases, finds or allocates the inode layout header, waits out layoutreturns or first-layoutget serialization, searches cached layout segments, and sends `nfs4_proc_layoutget()` if needed. Successful replies are processed by `pnfs_layout_process()`, which validates the returned range, asks the layout driver to allocate an lseg, updates layout stateid/barriers, inserts the segment into the cache, and marks return-on-close segments.

PGIO submission then calls `pnfs_generic_pg_readpages()` or `pnfs_generic_pg_writepages()`. These allocate a normal `nfs_pgio_header`, attach an lseg reference, build generic PGIO arguments, and call the layout driver's `read_pagelist()` or `write_pagelist()` hook. `PNFS_NOT_ATTEMPTED` falls back to MDS I/O by recoalescing the pages, `PNFS_TRY_AGAIN` retries through pNFS, and `PNFS_ATTEMPTED` leaves completion to the layout driver. Layout-driver completion uses `pnfs_ld_read_done()` and `pnfs_ld_write_done()` to invoke MDS completion callbacks or resend to the MDS on pNFS errors.

Layout returns are driven by recall/error/close paths. Matching lsegs are invalidated or marked `NFS_LSEG_LAYOUTRETURN`, and live I/O references decide whether the return can be sent immediately or must be deferred. `_pnfs_return_layout()` commits outstanding layout state, marks all segments for return, optionally calls the driver's `return_range()`, sends `LAYOUTRETURN`, waits for completion, and releases lsegs. `pnfs_roc()` can compound return-on-close into a close operation when no open state prevents it. Layoutcommit is triggered after successful pNFS writes by `pnfs_set_layoutcommit()` and sent by `pnfs_layoutcommit_inode()`.

## Dependencies

This file depends on NFSv4 state management, SunRPC task semantics, pageio machinery from `pagelist.c`, device-id helpers from `pnfs_dev.c`, data-server commit/connect helpers from `pnfs_nfs.c`, and layout-driver callbacks declared in `pnfs.h`. It calls external NFSv4 procedures such as `nfs4_proc_layoutget()`, `nfs4_proc_layoutreturn()`, `nfs4_proc_layoutcommit()`, and NFSv4.2 layoutstats helpers. It uses inode locks, client locks, RCU, refcounts, atomic counters, bit locks, credentials, and dirty-inode/writeback helpers.

## Integration Points

Layout drivers integrate by registering `struct pnfs_layoutdriver_type` and supplying allocation, I/O, commit, device-id, return, and stats hooks. The ordinary NFS pageio layer integrates through descriptor ops and uses the pNFS generic pageio helpers when a pNFS-capable driver is active. NFSv4 open paths integrate through `pnfs_lgopen_prepare()` and `pnfs_parse_lgopen()` for layoutget-on-open. State-recovery paths call bulk destroy/recover helpers to invalidate layouts by fsid, clientid, or reboot. Device caches are invalidated via `nfs4_deviceid_mark_client_invalid()` and `nfs4_deviceid_purge_client()`.

## Risks

The highest-risk areas are stateid sequencing, layoutget/layoutreturn serialization, and refcount ownership. `plh_barrier`, `plh_outstanding`, `NFS_LAYOUT_FIRST_LAYOUTGET`, `NFS_LAYOUT_RETURN`, and `NFS_LAYOUT_DRAIN` coordinate races with recalls and must be preserved carefully. Lseg references are held by the layout list, active I/O, layoutcommit lists, and return lists; a missed `pnfs_put_lseg()` or premature invalidation can leak memory or allow I/O on recalled layouts. Error fallback must avoid deadlocks with layoutreturn and must not lose pages during recoalescing. Threshold hints and fail-bit retry timers intentionally divert I/O to the MDS; mistakes there can cause persistent pNFS disablement or excessive layoutget traffic.

## Test/Build Signals

Build signals include successful linking of exported pNFS symbols and layout-driver modules against `pnfs.h`. Runtime validation should cover layoutdriver selection at mount, cached and uncached LAYOUTGET, read/write through data servers, fallback to MDS on `PNFS_NOT_ATTEMPTED` and pNFS errors, recall-triggered LAYOUTRETURN, return-on-close, layoutcommit after writes, reboot/clientid/fsid layout destruction, and optional NFSv4.2 layoutstats. Tracepoints from `nfs4trace.h` and `nfstrace.h` should show expected update-layout, pNFS read/write, layoutreturn, and PGIO error transitions.
