# Research: sources/linux/fs/9p/vfs_addr.c

## Purpose
Implements 9P address-space operations through the netfs library.

## Important APIs/data structures
Important APIs are `v9fs_req_ops` and `v9fs_addr_operations`. Helpers include `v9fs_init_request`, `v9fs_free_request`, `v9fs_issue_read`, `v9fs_begin_writeback`, and `v9fs_issue_write`.

## Control flow
Netfs calls initialize requests by acquiring an appropriate fid from the file or inode, sets transfer size from msize/iounit, and stores the fid in `netfs_priv`. Read subrequests call `p9_client_read`, mark EOF/clear-tail/progress flags, and terminate the subrequest. Writeback locates a writable open fid only when dirty data exists; write subrequests call `p9_client_write`. Cleanup drops the fid reference.

## Dependencies
Depends on Linux netfs, folio/pagecache address-space helpers, p9 client read/write, fid lookup, and cache definitions.

## Integration points
`vfs_inode.c` assigns `v9fs_addr_operations` to inode mappings, and file open/create paths register open fids so netfs writeback can find a usable handle.

## Risks
Writeback requires an open writable fid; missing one triggers WARN and failure. Transfer sizing must honor both client msize and fid iounit. EOF and zero-tail handling must match sparse/extended file semantics.

## Test/build signals
Build signal is common 9P object compilation. Runtime signals include buffered reads, readahead, dirty folio writeback, direct I/O fallback behavior, and no WARNs for expected writeback fids.
