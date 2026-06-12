# Research: sources/linux/fs/nfs/read.c

## Purpose
This file implements buffered and readahead read I/O for the NFS client. It allocates read pageio headers, builds `nfs_page` requests from folios, selects MDS or pNFS read operations, handles short reads/EOF, and completes folio unlock/uptodate/error state.

## Important APIs/data structures
- `nfs_pageio_init_read`, `nfs_pageio_complete_read`, and `nfs_pageio_reset_read_mds` configure read batching.
- `nfs_read_add_folio` converts a folio and open context into an `nfs_page` read request.
- `nfs_async_read_completion_ops` supplies completion and error cleanup callbacks.
- `nfs_rw_read_ops` provides generic read header allocation, done/result, and initiation callbacks.
- `nfs_rdata_cachep` is the slab cache for `struct nfs_pgio_header`.

## Control flow
`nfs_read_folio` first flushes pending writes for the locked folio, rejects stale inodes, then tries netfs-assisted reads before falling back to `nfs_do_read_folio`. The fallback path initializes pageio, queues the folio, completes the read, waits for the folio lock to clear, and checks the open context error. `nfs_readahead` follows a similar path over a sequence of readahead folios. RPC completion enters `nfs_readpage_done`, then `nfs_readpage_result`, and finally `nfs_read_completion`, which zeros EOF regions, marks page groups uptodate, stores errors, unlocks folios, and releases requests.

## Dependencies
The file depends on generic NFS pageio, `nfs_page` request management, netfs/fscache hooks, pNFS layout drivers, delegation atime updates, tracepoints, and task I/O accounting. Protocol-specific behavior is supplied through `NFS_PROTO(inode)->read_setup` and `read_done`.

## Integration points
Address-space operations call `nfs_read_folio` and `nfs_readahead`. pNFS drivers can replace `nfs_pgio_rw_ops` with layout read operations. Netfs integration can absorb reads before NFS RPC fallback. The write path is coupled through `nfs_wb_folio`, which prevents reading stale locally dirty data.

## Risks
Short reads require careful retry logic; zero-byte progress becomes `-EIO`. EOF handling must zero only invalid ranges without losing valid data. Readahead can operate without an explicit file, so open-context lookup failures return `-EBADF`. pNFS non-RPC layout drivers signal retry-through-MDS by setting `pnfs_error`.

## Test/build signals
Build coverage follows NFS client pagecache support. Runtime signals include single-page reads, large readahead, EOF reads into partially filled folios, stale inode handling, fscache/netfs fallback, and pNFS read fallback to MDS. Tracepoints `trace_nfs_aop_readpage*`, `trace_nfs_initiate_read`, and `trace_nfs_readpage_done` are useful validation signals.
