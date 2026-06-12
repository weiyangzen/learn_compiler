# Research: sources/linux/fs/afs/file.c

## Purpose
`file.c` provides regular-file VFS operations, open/release key management, netfs read integration, mmap tracking, and file-size helpers for AFS. It connects Linux buffered/direct reads and writes to AFS fileserver fetch/store operations while preserving callback coherency.

## Important APIs and data structures
- `afs_file_operations`, `afs_file_inode_operations`, and `afs_file_aops` install file VFS, inode, and address-space hooks.
- `afs_req_ops` is the `netfs_request_ops` implementation used for reads, writes, cache invalidation, and writeback.
- `struct afs_file` stores the per-open key and writeback key reference.
- `struct afs_wb_key` tracks keys needed for writeback after write opens close.
- `afs_fetch_data_operation` binds netfs read subrequests to AFS/YFS fetch RPCs.
- `afs_set_i_size()` updates inode size, block count, and cache size coherently.

## Control flow
Open obtains a cell key, validates the vnode, caches a writeback key if opened for write, handles `O_TRUNC`, uses the fscache cookie, and stores `struct afs_file` in `file->private_data`. Release fsyncs writers, drops the writeback key, unuses the fscache cookie with auxiliary metadata when needed, and prunes stale writeback keys.

Reads go through `afs_file_read_iter()` or splice read, start netfs read-side serialization, validate callbacks with the open key, then use filemap/netfs helpers. Netfs read subrequests call `afs_issue_read()`, allocate an `afs_operation`, and either issue synchronous fetches or asynchronous rxrpc fetches for readahead/iocb reads. Completion updates status, byte counters, and netfs subrequest termination. Mmap setup installs `afs_vm_ops`, tracks vnodes with active mmaps, and only maps cached pages when the vnode remains valid.

## Dependencies
This file depends on `internal.h`, Linux netfs, fscache, rxrpc call processing, filemap, mmap, writeback, and AFS write helpers from `write.c`. It calls fileserver stubs in `fsclient.c`, YFS equivalents, callback validation, cache permit/invalidations, and operation lifecycle functions.

## Integration points
`inode.c` assigns these operations to regular-file inodes. `fsclient.c` delivers `FS.FetchData` replies into netfs subrequest iterators. `write.c` supplies writeback and store-data integration through `afs_req_ops`. Callback code uses the open-mmap list to invalidate mappings. Locking is exposed through `afs_lock` and `afs_flock`.

## Risks
Async reads must correctly hand off `afs_call` and `afs_operation` references across workqueue callbacks. Fetch replies can return less, more, or zero data, so transferred bytes and EOF flags must be maintained precisely. Key lifetime is split between open files and writeback keys. Mmap accounting is synchronized with callback break handling and can leak list entries if counts are mishandled.

## Test/build signals
Build signals include all netfs callbacks and operation tables resolving. Runtime signals include successful buffered reads, readahead, direct/unbuffered reads, mmap fault/map-pages behavior after callback breaks, writer release fsync, fscache cookie use/unuse, and trace events for netfs subrequest submission/completion.
