# Research: sources/linux/fs/nfs/flexfilelayout/flexfilelayout.c

## Purpose
`flexfilelayout.c` implements the NFSv4 pNFS flexfiles layout driver. It decodes flexfile layout segments returned by the metadata server, tracks mirrors and data-server stripes, drives read/write/commit I/O to selected data servers, records per-device statistics, reports data-server errors, and registers the `LAYOUT_FLEX_FILES` layoutdriver with the pNFS core.

## Important APIs/data structures
The file builds around `struct pnfs_layoutdriver_type flexfilelayout_type`, whose callbacks include layout header allocation, layout segment allocation/free/insert, pageio read/write ops, data-server commit ops, layoutreturn preparation, layoutstats preparation, deviceid allocation, and I/O cancellation.

Important local helpers include:

- `ff_layout_alloc_layout_hdr()` / `ff_layout_free_layout_hdr()` for `struct nfs4_flexfile_layout` lifetime.
- `ff_layout_alloc_lseg()` for XDR decoding of stripe unit, mirror count, per-stripe deviceid, efficiency, stateid, filehandles, and DS credentials.
- `ff_layout_alloc_mirror()`, `ff_layout_add_mirror()`, `ff_layout_put_mirror()`, and `ff_layout_free_mirror()` for shared mirror reuse and refcounting.
- `ff_layout_pg_read_ops` and `ff_layout_pg_write_ops` for NFS pageio coalescing and DS choice.
- `ff_layout_read_pagelist()`, `ff_layout_write_pagelist()`, and `ff_layout_initiate_commit()` for DS RPC submission.
- `ff_layout_async_handle_error_v3()` and `_v4()` for protocol-specific retry/fallback decisions.
- `ff_layout_prepare_layoutreturn()` and `ff_layout_prepare_layoutstats()` for XDR feedback to the MDS.

The main data structures are defined in the companion header: `struct nfs4_flexfile_layout`, `struct nfs4_ff_layout_segment`, `struct nfs4_ff_layout_mirror`, and `struct nfs4_ff_layout_ds_stripe`.

## Control flow
Module load calls `nfs4flexfilelayout_init()`, which registers `flexfilelayout_type`. When pNFS receives a flexfile layout, `ff_layout_alloc_lseg()` decodes the opaque layout response into a layout segment with one or more mirrors. Each mirror owns a set of DS stripes; each stripe has a deviceid, DS stateid, filehandle versions, credentials, local I/O state, and read/write stats.

For reads, `ff_layout_pg_init_read()` obtains or refreshes a read layout, avoids RW layouts if requested by layout flags, chooses the best reachable mirror by efficiency, and sets the pageio block size from the DS version. `ff_layout_read_pagelist()` then prepares the DS connection, derives the DS client and credential, selects the DS filehandle/stateid, optionally opens a local I/O filehandle, records layoutstats start state, and submits `nfs_initiate_pgio()`.

For writes, `ff_layout_pg_get_mirror_count_write()` maps write pageio mirrors to flexfile mirrors. `ff_layout_pg_init_write()` requires every mirror to be usable for RW layouts, sets each mirror's write block size, and falls back to MDS only if the layout allows it. `ff_layout_write_pagelist()` submits the write to the selected DS and assigns a DS commit index derived from mirror index and stripe id.

RPC callbacks perform protocol setup, layoutstats accounting, error handling, and release-time resend decisions. Reads may retry another DS mirror, retry through pNFS, or fall back to the MDS. Writes and commits also mark layoutcommit state so the MDS can learn committed ranges. Commit I/O is routed through `pnfs_generic_commit_pagelist()` with `ff_layout_initiate_commit()` as the DS submitter.

Layoutreturn and layoutstats collect DS I/O errors and per-device counters, encode flexfile-specific opaque XDR, and free private stats/error objects through `nfs4_xdr_opaque_ops`.

## Dependencies
This file depends on Linux NFS client core headers, pNFS support, NFSv4 session/state machinery, NFSv4.2 layoutstats/layouterror support, SUNRPC metrics, local I/O helpers, credential handling, XDR streams, and generic NFS pageio/commit helpers. Its direct local dependency is `flexfilelayout.h`; DS allocation and error-list helpers are implemented in `flexfilelayoutdev.c`.

## Integration points
The primary integration point is `flexfilelayout_type`, exported to the pNFS core by `pnfs_register_layoutdriver()`. It plugs into generic NFS page I/O via `struct nfs_pageio_ops`, generic pNFS commit management via `struct pnfs_commit_ops`, SUNRPC async task callbacks via `struct rpc_call_ops`, and NFSv4.2 feedback paths through layoutreturn, layouterror, and layoutstats opaque encoders.

The file also integrates with MDS fallback paths by calling `nfs_pageio_reset_read_mds()`, `nfs_pageio_reset_write_mds()`, `pnfs_read_done_resend_to_mds()`, and `pnfs_write_done_resend_to_mds()` when DS use fails or layout flags permit fallback.

## Risks
The largest risks are in XDR decoding bounds, mirror/stripe count limits, and lifetime/refcount ownership of shared mirrors and DS clients. Layout flags can prohibit MDS fallback, which turns temporary DS failures into retry loops or hard errors if not handled carefully. Error handling differs between NFSv3 and NFSv4 DS clients, so status translation mistakes can delete deviceids, mark layouts for return, or retry indefinitely. Layoutstats state is updated under mirror locks but consumed during layoutreturn/layoutstats paths, so missing refcounts or stale private pointers would be dangerous.

Another risk is the assumption, repeated in comments, that only one DS version or one filehandle version is effectively selected. Any future multi-version selection would need changes in filehandle/stateid choice, rsize/wsize selection, and commit paths.

## Test/build signals
Build coverage requires NFS client, pNFS, and this flexfile layout module. Additional branches compile under `CONFIG_NFS_V4_2` for layouterror/layoutstats and `CONFIG_NFS_LOCALIO` for local filehandle I/O. Runtime signals include successful registration messages, pNFS read/write/commit tracepoints, MDS fallback tracepoints, layoutstats submission, layouterror RPCs, and absence of layoutreturn/XDR allocation failures under DS failure injection.
