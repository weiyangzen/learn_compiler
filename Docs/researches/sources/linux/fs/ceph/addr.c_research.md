# Research: sources/linux/fs/ceph/addr.c

## Purpose

`addr.c` implements CephFS address-space, netfs, mmap, inline-data, writeback, and pool-permission behavior. It is the bridge between Linux page-cache/netfs operations and Ceph OSD object reads and writes, while preserving Ceph snapshot ordering, capability accounting, fscrypt alignment, fscache interaction, metrics, and forced-unmount error behavior.

## Important APIs and Data Structures

- `ceph_aops` supplies the inode mapping operations: `netfs_read_folio`, `netfs_readahead`, `ceph_writepages_start`, `ceph_write_begin`, `ceph_write_end`, `ceph_dirty_folio`, `ceph_invalidate_folio`, `netfs_release_folio`, `noop_direct_IO`, and `filemap_migrate_folio`.
- `ceph_netfs_ops` supplies netfs callbacks for request setup/freeing, read preparation, read issuing, readahead expansion, and write-begin conflict checks.
- `struct ceph_writeback_ctl` is the local writeback state machine: snapshot context, size/truncate state, scan range, folio batch, OSD op/page arrays, write size, and encryption/cache bookkeeping.
- `page->private` / folio private data stores a referenced `struct ceph_snap_context` for dirty folios; this is the key association between page-cache dirtiness and the Ceph snapshot context that must be written.
- `ceph_pool_perm` entries are cached in `mdsc->pool_perm_tree` and record whether the client has read/write access to a data pool and optional namespace.

## Control Flow

- Dirtying starts in `ceph_dirty_folio()`: it increments `mdsc->dirty_folios`, selects either a pending cap-snap context or the inode head snap context, updates `i_wrbuffer_ref` counters, attaches the snap context to the folio, and delegates final dirty marking to fscache/netfs.
- Invalidation enters `ceph_invalidate_folio()`: only full-folio invalidation detaches the snap context and releases write-buffer cap refs; partial invalidations preserve accounting.
- Reads are netfs-driven. `ceph_init_request()` may acquire cache caps for readahead; `ceph_netfs_prepare_read()` caps subrequest length at object/mount boundaries; `ceph_netfs_issue_read()` handles shutdown, inline data fallback, fscrypt-aligned sparse reads, OSD request construction, and async completion through `finish_netfs_read()`.
- `finish_netfs_read()` maps Ceph OSD results into netfs subrequest state, clears tails for holes/short reads, decrypts encrypted sparse extents, updates metrics, releases temporary page vectors, and terminates the subrequest.
- Writeback starts at `ceph_writepages_start()`: it rejects forced unmounts, finds the oldest dirty snap context, tags pages for sync writeback, scans dirty folios, filters by snap context and EOF, batches contiguous/non-contiguous extents into OSD ops, submits async writes with `ceph_submit_write()`, and loops to preserve snapshot order.
- `writepages_finish()` completes async OSD writes: it records mapping errors, frees fscrypt bounce pages, drops page snap-context refs, ends writeback, releases dirty folio counters and wrbuffer refs, optionally removes cache-invalid pages, updates metrics, and releases OSD blockers.
- `write_folio_nounlock()` is the synchronous single-folio path used when a dirty folio from an older context must be written before a new write can proceed.
- Write begin/end use netfs but call `ceph_find_incompatible()` to prevent a folio from being dirtied in an incompatible snapshot context. `ceph_write_end()` updates size, marks dirty, unlocks the folio, and may trigger cap checks.
- mmap faults use `ceph_filemap_fault()` for read faults and inline-data fallback, while `ceph_page_mkwrite()` acquires write/buffer caps, resolves incompatible snap contexts, marks the folio dirty, and dirties file-write caps.
- Inline data is copied to page cache by `ceph_fill_inline_data()` and converted to object data by `ceph_uninline_data()`.
- Pool permission checks use `ceph_pool_perm_check()` and `__ceph_pool_perm_get()` to issue one OSD stat and one OSD create probe, then cache read/write permission bits on the inode and in the MDS client's rbtree.

## Dependencies

- Linux VFS/page-cache/netfs APIs: address-space operations, folios, writeback control, readahead, iter I/O, mmap fault helpers, fscache hooks, and netfs read completion.
- Ceph client subsystems from the listed file's includes: superblock/inode state, MDS client/caps, OSD client, object layout/striper mapping, metrics, subvolume metrics, fscache wrappers, and fscrypt wrappers.
- Snapshot and cap accounting depends on `ceph_inode_info` fields such as `i_cap_snaps`, `i_head_snapc`, `i_wrbuffer_ref`, `i_wrbuffer_ref_head`, truncate state, inline version, layout, and pool flags.

## Integration Points

- VFS integrates through `ceph_aops` and `ceph_vmops`; netfs integrates through `ceph_netfs_ops`.
- OSD I/O is submitted through `ceph_osdc_new_request()`, `ceph_osdc_start_request()`, and `ceph_osdc_wait_request()`.
- Capability code is called for read/write permission acquisition, write-buffer ref release, dirty metadata marking, and cap rechecking.
- `cache.h` fscache helpers are used to mark dirty folios, write clean data into cache, invalidate cache, and unpin writeback.
- `crypto.h` helpers align encrypted I/O, allocate/decrypt/encrypt fscrypt bounce/page arrays, and map encrypted page-cache pages back to original pages.

## Risks

- Dirty folio accounting is fragile: folio private snap-context refs, `i_wrbuffer_ref`, cap-snap `dirty_pages`, and `mdsc->dirty_folios` must remain balanced across invalidation, writeback, errors, and forced unmount.
- Snapshot ordering is mandatory; writing newer head pages before older cap-snap pages can violate snapshot contents.
- Encrypted I/O must be block aligned; several code paths round size/offset and warn on bad encrypted writes or sparse extents.
- Async writeback ownership of page arrays and fscache private bits is subtle, especially when a request has fewer ops than collected pages.
- Pool permission probing creates/writes the first object for non-snapshot regular files; the code explicitly skips snapshots to avoid orphan object creation.
- Shutdown/blocklist handling must propagate `-EIO` or blocklisted state without leaving OSD stopping blockers, page locks, or inode refs behind.

## Test/Build Signals

- Build coverage should include `CONFIG_CEPH_FS`, `CONFIG_CEPH_FSCACHE`, and `CONFIG_FS_ENCRYPTION` combinations because many branches compile differently.
- Useful runtime signals include buffered read/write, readahead, mmap fault and page-mkwrite, inline-data read/uninline, encrypted reads/writes, sparse reads, snapshot writeback ordering, fscache writeback, and forced-unmount paths.
- Kernel diagnostics to watch include `WARN_ON_ONCE`/`BUG_ON` around dirty pages, encrypted alignment, page-array ownership, cap-snap lookup, and pool permission cache consistency.
