# Research: sources/linux/fs/netfs/read_pgpriv2.c

## Purpose
`read_pgpriv2.c` implements deprecated copy-to-cache support using folio `PG_private_2`. It creates a secondary write request to copy downloaded read data into the local cache after folios are filled.

## Important APIs/Data Structures
- Provides `netfs_pgpriv2_copy_to_cache()`, `netfs_pgpriv2_end_copy_to_cache()`, and `netfs_pgpriv2_unlock_copied_folios()`.
- Internal `netfs_pgpriv2_begin_copy_to_cache()` creates a `NETFS_PGPRIV2_COPY_TO_CACHE` write request.
- Uses `rreq->copy_to_cache`, `NETFS_RREQ_FOLIO_COPY_TO_CACHE`, rolling buffer state, write stream 1, and folio private_2 bits.

## Control Flow
When read collection wants a folio copied, it lazily creates a cache write request, marks the folio private_2, appends it to the rolling buffer, and advances write subrequests over the valid portion up to EOF. End-of-read flushes outstanding cache writes, marks all queued, wakes the collector if needed, and drops the request reference. The copy write collector calls `netfs_pgpriv2_unlock_copied_folios()` to clear private_2 on folios whose cache write range has completed.

## Dependencies
Depends on `write_issue.c` for cache write request creation and advancement, rolling buffer helpers, FS-Cache resources from the original read request, and folio private_2 APIs.

## Integration Points
Called only from read collection paths when `NETFS_RREQ_USE_PGPRIV2`/copy-to-cache behavior is active. It bridges the read collector with the write collector using a hidden secondary request.

## Risks
The file is explicitly deprecated; PG_private_2 use can block folio release and complicate reclaim. If cache resources are unavailable, copy-to-cache is disabled by storing `ERR_PTR(-ENOBUFS)`. Large folios can generate many subrequests when write size is small. Correct EOF/i_size handling is necessary to avoid copying beyond valid data.

## Test/Build Signals
Runtime signals include `netfs_n_wh_copy_to_cache`, trace events for copy-to-cache start/end, folio private_2 clearing, and absence of `not marked private_2` warnings. Regression tests should include cache copy failure and reclaim during private_2 writeback.
