# Research: sources/linux/include/linux/nfs_page.h

## Purpose
Declares NFS page-cache request wrappers and page I/O aggregation descriptors used by read, write, commit, pNFS, and direct I/O paths.

## Important APIs/Data Structures
`nfs_page` tracks one page/folio request, lock context, offsets, byte count, refcount, flags, write verifier, page group links, and I/O attempt count. `nfs_pageio_ops` and `nfs_rw_ops` define aggregation and RPC operation callbacks. `nfs_pgio_mirror` and `nfs_pageio_descriptor` aggregate requests, support pNFS mirroring, completion ops, layout segments, direct requests, and optional netfs state. APIs create/release requests, initialize/add/resend/complete pageio descriptors, lock/sync page groups, and wait for async I/O counters. Inline helpers translate request to folio/page/inode, compute max length, lock/list-manipulate requests, compute offsets, and get open context.

## Control Flow
NFS read/write paths create `nfs_page` requests, add them to a pageio descriptor, coalesce or split them through `pg_test`, issue RPC through `pg_doio`/`rw_initiate`, and complete/unlock/release grouped requests when RPCs finish.

## Dependencies
Depends on lists, page cache/folios, wait queues, SUNRPC auth, NFS XDR request/response types, and krefs.

## Integration Points
Bridges NFS VFS read/write/writeback code with RPC page I/O, pNFS layout mirroring, commit accounting, direct I/O, and optional fscache/netfs integration.

## Risks
Page group flags and locking are concurrency-sensitive. Folio versus page union access depends on `PG_FOLIO`. Coalescing must honor page boundaries, mirror limits, and layout constraints to avoid corrupt I/O.

## Test/Build Signals
Build NFS read/write paths with pNFS and fscache options. Tests should cover buffered reads/writes, direct I/O, folio-backed requests, page group lock contention, resend after retry, mirror counts up to limits, and commit verifier handling.
