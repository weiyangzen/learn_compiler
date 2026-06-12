# Research: sources/linux/fs/nfs/pnfs_nfs.c

## Purpose

`pnfs_nfs.c` provides generic helpers for file-based pNFS layout drivers that use NFS data servers. It handles DS read/write release callbacks, DS commit bucket management, commit retry/recovery, data-server address caching, NFSv3/NFSv4 data-server connection setup, multipath address decoding, request commit marking, and pNFS-aware sync.

## Important APIs/Data Structures

- Generic release/completion helpers: `pnfs_generic_rw_release()`, `pnfs_generic_prepare_to_resend_writes()`, `pnfs_generic_write_commit_done()`, and `pnfs_generic_commit_release()`.
- Commit data structures managed here include `struct pnfs_commit_array` and `struct pnfs_commit_bucket`, grouped by layout segment and per-DS commit index.
- Commit APIs include `pnfs_alloc_commit_array()`, `pnfs_free_commit_array()`, `pnfs_add_commit_array()`, `pnfs_generic_clear_request_commit()`, `pnfs_generic_ds_cinfo_release_lseg()`, `pnfs_generic_ds_cinfo_destroy()`, `pnfs_generic_scan_commit_lists()`, `pnfs_generic_recover_commit_reqs()`, `pnfs_generic_commit_pagelist()`, and `pnfs_layout_mark_request_commit()`.
- Data-server cache APIs include `nfs4_pnfs_ds_add()` and `nfs4_pnfs_ds_put()`.
- Data-server connection and decode APIs include `nfs4_pnfs_ds_connect()`, `nfs4_pnfs_v3_ds_connect_unload()`, and `nfs4_decode_mp_ds_addr()`.
- Sync integration is provided by `pnfs_nfs_generic_sync()`.

## Control Flow

For writes that need DS commit, a layout driver calls `pnfs_layout_mark_request_commit()`. The helper looks up or creates a commit array for the lseg, selects the DS bucket, takes an lseg reference for non-empty buckets, marks the request `PG_COMMIT_TO_DS`, increments DS written accounting, puts the request on the bucket's written list, and marks the folio unstable. If the lseg is invalid or setup fails, the write is rescheduled through completion ops.

Commit scanning starts in `pnfs_generic_scan_commit_lists()`, which walks commit arrays under RCU and moves requests from bucket `written` lists to `committing` lists while adjusting `nwritten`/`ncommitting`. `pnfs_generic_commit_pagelist()` then builds commit data for ordinary MDS pages and DS bucket pages. MDS pages use the normal `nfs_initiate_commit()` path; DS pages call the layout driver's supplied `initiate_commit()` callback. Release flows complete the request, drop the lseg and DS client references, and release commit data. Recovery helpers pull written or committing requests back for retry and free bucket lseg references when buckets become empty.

Data-server caching starts with decoded address lists. `nfs4_pnfs_ds_add()` either finds an existing DS in the per-net namespace cache whose address set matches or creates a new cache entry and splices in the address list. `nfs4_pnfs_ds_connect()` serializes connection attempts with `NFS4DS_CONNECTING`, honors temporary device unavailability, and dispatches to NFSv3 or NFSv4 connection setup. NFSv3 setup dynamically requests `nfs3_set_ds_client`; NFSv4 setup creates an NFSv4 DS client, initializes a session, and may add trunked transports. `nfs4_decode_mp_ds_addr()` parses RFC-style netid/address strings from XDR into sockaddr, transport ID, and printable remote strings.

## Dependencies

The file depends on NFS page and commit infrastructure, pNFS types from `pnfs.h`, NFSv4 session helpers, NFS network namespace state from `netns.h`, SunRPC address and transport helpers, NFSv3 DS connection symbol lookup, NFSv4 DS client/session helpers, RCU, spinlocks, refcounts, mutex-protected commit lists, and tracepoints from `nfs4trace.h`. It also depends on layout-driver commit ops to set up DS commit arrays and initiate data-server commits.

## Integration Points

File-layout and flex-files style layout drivers can reuse this code for common DS commit handling and connection management. `pnfs.h` inline commit helpers route generic NFS commit scanning and commit-list operations to these functions when DS commit info is present. `pnfs.c` calls `pnfs_nfs_generic_sync()` for layout types that must flush DS commits before layoutcommit. Device-id decode paths use `nfs4_decode_mp_ds_addr()` to build address lists and `nfs4_pnfs_ds_add()` to cache DS objects. Layout-driver RPC callbacks use `pnfs_generic_rw_release()` and `pnfs_generic_commit_release()` to release DS client references cleanly.

## Risks

Commit bucket lifetime is the major risk. Buckets hold lseg references only while written/committing lists are non-empty, and commit arrays are RCU-visible while also refcounted; missing a get/put can leak lsegs or free arrays while scanners still walk them. `nwritten` and `ncommitting` accounting must stay paired with list movement or commit scheduling can stall. DS connection serialization must always clear `NFS4DS_CONNECTING` on exit or waiters can hang. Address matching deliberately treats one address list as a subset, so cache aliasing behavior depends on server-provided multipath lists. XDR address parsing must free all allocated strings and address records on malformed input.

## Test/Build Signals

Build signals include successful linkage against NFSv3 optional DS connection symbols, NFSv4 DS client/session helpers, and exported pNFS commit/data-server helpers. Runtime validation should cover DS cache reuse by address, IPv4 and IPv6 address decode, NFSv3 and NFSv4 DS connection success/failure, session trunking alias addition, DS commit scan/commit/release, commit retry after verifier mismatch or resend preparation, lseg release when commit buckets empty, and `pnfs_nfs_generic_sync()` flushing commits before layoutcommit. `trace_pnfs_ds_connect` is a key signal for data-server connection outcomes.
