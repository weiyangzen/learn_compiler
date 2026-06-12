# Research: sources/linux/fs/nfs/filelayout/filelayout.c

## Purpose
`filelayout.c` implements the pNFS NFSv4.1 files layout driver. It decodes file layout segments, chooses data servers and offsets for reads/writes/commits, handles data-server errors and fallback to the metadata server, manages pNFS commit buckets, and registers the layout driver with the pNFS core.

## Important APIs and Data Structures
The file registers `filelayout_type`, a `struct pnfs_layoutdriver_type` for `LAYOUT_NFSV4_1_FILES`. It supplies layout header allocation/freeing, segment allocation/freeing, pageio read/write ops, data-server info access, read/write pagelist operations, deviceid allocation/freeing, and sync handling.

Core data structures come from `filelayout.h`: `struct nfs4_filelayout`, `struct nfs4_filelayout_segment`, and `struct nfs4_file_layout_dsaddr`. Important operation tables include `filelayout_read_call_ops`, `filelayout_write_call_ops`, `filelayout_commit_call_ops`, `filelayout_pg_read_ops`, `filelayout_pg_write_ops`, and `filelayout_commit_ops`.

## Control Flow
Layout segment allocation calls `filelayout_decode_layout()` to parse XDR layout data into deviceid, stripe type, commit-through-MDS flag, stripe unit, first stripe index, pattern offset, and filehandle array. `filelayout_check_layout()` validates layout parameters, while `filelayout_check_deviceid()` resolves the deviceid to a referenced `dsaddr` and checks stripe/filehandle consistency.

Read and write pageio initialization obtains or validates a layout segment through `fl_pnfs_update_layout()`. `filelayout_pg_test()` prevents coalescing requests across stripe-unit boundaries for striped layouts. `filelayout_read_pagelist()` and `filelayout_write_pagelist()` compute the stripe index, map it to a data-server index, prepare/connect the DS, select the DS filehandle, translate dense-layout offsets, attach DS client state to the header, and initiate async NFS I/O against the data server.

Async callbacks set up NFSv4.1 sessions and stateids, then process completion through MDS operation callbacks. `filelayout_async_handle_error()` classifies sequence/session delay, layout-invalidating, and connection errors. Recoverable delay/grace errors restart the RPC; layout/device errors mark layouts or deviceids failed and reset I/O through the MDS.

Commit flow marks write requests either on the MDS commit list or DS-specific pNFS commit buckets. `filelayout_initiate_commit()` chooses the DS/client/filehandle for a commit bucket and initiates commit RPCs. Commit completion can resend writes through generic pNFS recovery and sets layoutcommit requirements.

## Dependencies
The implementation depends on the NFSv4.1 session layer, pNFS core helpers, generic NFS pageio and commit helpers, deviceid cache functions, data-server client creation, NFS protocol read/write/commit setup, XDR decode APIs, folios for XDR scratch space, and trace/statistics infrastructure. It uses `filelayoutdev.c` functions for stripe-to-DS mapping and DS preparation.

## Integration Points
The module registers at init via `pnfs_register_layoutdriver()` and unregisters at exit. The NFS pNFS core calls the driver through `filelayout_type` when the server returns file layouts. The driver integrates with normal NFS read/write pageio by providing pNFS-specific pageio operations and with direct/cached writeback through pNFS commit ops. Deviceid allocation is delegated to `nfs4_fl_alloc_deviceid_node()` in `filelayoutdev.c`.

## Risks
Incorrect XDR decode or validation can accept malformed layouts and index past filehandle or DS arrays. Stripe math must match RFC dense/sparse semantics or data will be sent to the wrong offset/server. Error classification is critical: some errors require session recovery, some require layout return/destruction, and others should retry. Fallback to MDS depends on setting `NFS_IOHDR_REDO` exactly once. Commit bucket selection must match write routing or unstable data may be committed to the wrong data server.

## Test and Build Signals
Build with `CONFIG_PNFS_FILE_LAYOUT`. Runtime validation requires pNFS file-layout servers with sparse and dense striping, multiple stripe units, layoutget-on-open, READ/WRITE to data servers, data-server commit, commit-through-MDS layouts, DS connection failures, NFSv4.1 session errors, layout invalidation errors, and MDS fallback. Tracepoints `trace_nfs4_pnfs_*` and data-server I/O metrics should show expected routing.
