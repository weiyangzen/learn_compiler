# Research: sources/linux/fs/nfs/write.c

## Purpose
This file implements NFS client buffered writeback, dirty request tracking, commit handling for unstable writes, pNFS write/commit integration, writeback congestion control, folio reclaim/migration support, and write/commit slab caches.

## Important APIs/data structures
- `nfs_pageio_init_write`, `nfs_pageio_reset_write_mds`, and `nfs_rw_write_ops` configure write pageio.
- `nfs_update_folio` records buffered writes into `nfs_page` requests.
- `nfs_writepages`, `nfs_write_inode`, `nfs_wb_all`, and `nfs_wb_folio` flush dirty data and commits.
- `nfs_commitdata_alloc`, `nfs_init_commit`, `nfs_initiate_commit`, `nfs_commit_inode`, and helpers implement COMMIT.
- `struct nfs_io_completion` defers post-write commit scheduling.
- Slab/mempool state includes `nfs_wdata_cachep`, `nfs_wdata_mempool`, `nfs_cdata_cachep`, and `nfs_commit_mempool`.

## Control flow
Buffered writes call `nfs_update_folio`, optionally expand to full page-aligned writes, set up or extend a dirty `nfs_page`, grow local inode size, and mark the folio dirty. Writeback scans dirty folios, locks and joins all page-group subrequests, queues them into pageio, starts writeback, and completes batches through protocol or pNFS write operations. Completion either removes requests for file-sync writes or moves unstable writes to commit lists. `nfs_write_inode` and completion callbacks scan commit lists, create `nfs_commit_data`, initiate COMMIT RPC or LOCALIO commit, and release pages after verifier validation.

## Dependencies
The file depends on MM folio/writeback APIs, NFS page request management, SunRPC, pNFS layout and data-server commit helpers, LOCALIO hooks, fscache invalidation, delegation timestamp/write delegation helpers, lock context checks, and NFS tracepoints. Protocol-specific behavior comes through `NFS_PROTO(inode)->write_setup`, `write_done`, `commit_setup`, and `commit_done`.

## Integration points
Address-space writeback calls `nfs_writepages`; file write paths call `nfs_update_folio`; read paths call `nfs_wb_folio` before reading dirty data. `super.c` uses `nfs_write_inode` via super operations. pNFS can replace generic pageio and commit paths. `sysctl.c` exposes `nfs_congestion_kb`, which drives the congestion thresholds here.

## Risks
This is a high-concurrency path with page-group locking, request references, commit-list accounting, and folio private state. Short writes must restart correctly, unstable-write verifiers must match after COMMIT, and fatal server errors must invalidate cache and report writeback errors. Credential key expiry can force synchronous writes or reject buffered writes. Congestion tuning can throttle writers globally per server.

## Test/build signals
Build signals include NFS client writeback plus optional pNFS, LOCALIO, fscache, and migration. Runtime validation should cover buffered write, mmap writeback, short write retry, unstable write plus COMMIT, verifier mismatch redirty, ENOSPC/EIO propagation, write delegation timestamp behavior, page reclaim, folio migration, pNFS MDS fallback, and sysctl-driven congestion behavior.
