# Research: sources/linux/fs/f2fs/node.c

## Purpose

`node.c` implements the F2FS node manager. It owns NAT cache management, free-NID discovery/allocation, node-page lookup and readahead, dnode path traversal, node truncation, xattr/inode recovery helpers, node writeback/fsync ordering, NAT flushing at checkpoint, and node-manager initialization/destruction.

## Important APIs/data structures

- Global caches: `nat_entry_slab`, `free_nid_slab`, `nat_entry_set_slab`, and `fsync_node_entry_slab`.
- NAT structures from `node.h` are managed through radix trees and lists: clean NAT entries, dirty NAT entry sets, and free/preallocated NID entries.
- NID APIs: `f2fs_build_free_nids()`, `f2fs_alloc_nid()`, `f2fs_alloc_nid_done()`, `f2fs_alloc_nid_failed()`, and shrinkers for NIDs/NATs.
- Node lookup APIs: `f2fs_get_node_info()`, `f2fs_get_dnode_of_data()`, `f2fs_get_node_folio()`, `f2fs_get_inode_folio()`, `f2fs_get_xnode_folio()`, and `f2fs_ra_node_page()`.
- Mutation APIs: `f2fs_new_inode_folio()`, `f2fs_new_node_folio()`, `f2fs_truncate_inode_blocks()`, `f2fs_truncate_xattr_node()`, `f2fs_remove_inode_page()`, and `f2fs_write_single_node_folio()`.
- Writeback APIs: `f2fs_fsync_node_pages()`, `f2fs_sync_node_pages()`, `f2fs_wait_on_node_pages_writeback()`, and address-space operations `f2fs_node_aops`.
- Recovery support APIs: `f2fs_recover_inline_xattr()`, `f2fs_recover_xattr_data()`, `f2fs_recover_inode_page()`, and `f2fs_restore_node_summary()`.

## Control flow

NAT lookup first checks the in-memory NAT radix tree, then the current segment NAT journal, then the NAT block on disk. Results are sanity-checked for valid block addresses and optionally cached. `set_node_addr()` updates a NAT entry, versioning removed nodes, marking dirty NAT sets, and updating fsync-related flags for roll-forward recovery.

Free-NID construction scans cached NAT bits, current segment journals, and NAT pages to populate `free_nid_list` and bitmaps. `f2fs_alloc_nid()` moves a free NID to `PREALLOC_NID`, `f2fs_alloc_nid_done()` removes it after successful allocation, and `f2fs_alloc_nid_failed()` either returns it to free state or frees the cache entry.

Dnode lookup uses `get_node_path()` to map a logical file block to inode/direct/indirect/double-indirect node offsets. `f2fs_get_dnode_of_data()` walks that path, allocating missing nodes in `ALLOC_NODE` mode, issuing readahead in RA mode, and returning the target node folio plus `ofs_in_node` and current data block address.

Node writes pass through `__write_node_folio()`: it validates footer and NAT state, sets fsync/dentry marks, optionally adds fsync node entries for ordering, starts writeback, writes via `f2fs_do_write_node_page()`, updates NAT with the new block address, decrements dirty-node accounting, and submits merged writes when needed. `f2fs_sync_node_pages()` flushes dirty nodes in ordered steps: indirect nodes, dentry dnodes, then file dnodes.

Checkpoint NAT flushing groups dirty NAT entries by NAT block, chooses journal versus NAT-page output depending on journal space and NAT bits, writes raw NAT entries, updates free-NID state, clears dirty flags, and frees empty NAT entry sets.

## Dependencies

This file depends on `f2fs.h`, `node.h`, `segment.h`, `xattr.h`, `iostat.h`, block-layer writeback, folio batches, radix trees, NAT/SIT/curseg journals, checkpoint locks, quota and inode accounting helpers, fault injection, tracepoints, and optional compression/read-only extent-cache behavior.

## Integration points

`namei.c` depends on this file for inode NID allocation and new inode node pages. `recovery.c` uses node info, dnode traversal, xattr recovery, inode-page recovery, and summary restoration. `iostat.c` is integrated through `f2fs_update_iostat()` on node reads and write I/O type propagation. Segment/checkpoint code relies on NAT flushing, node summaries, block invalidation, and node writeback. Xattr and inline-data paths call into node folios for storage and recovery.

## Risks

- NAT, NID, and dirty-node state is protected by a mix of rwsems, spinlocks, mutexes, folio locks, and checkpoint semaphores; lock ordering mistakes can deadlock checkpoint, writeback, or allocation.
- NID lifecycle correctness depends on always resolving PREALLOC state through either done or failed paths.
- Node footer and NAT inconsistency handling frequently sets `SBI_NEED_FSCK`; tests must exercise corrupted-NAT and corrupted-footer paths.
- Fsync recovery depends on `FSYNC_BIT`, `DENT_BIT`, `HAS_FSYNCED_INODE`, and `HAS_LAST_FSYNC` state being updated consistently in writeback and checkpoint.
- `f2fs_sync_node_pages()` intentionally orders node flushing; changing the ordering can break recoverability expectations.
- The local source snapshot contains apparent syntax defects: duplicate `struct nat_entry *ne;` in `__lookup_nat_cache()`, duplicate `pgoff_t index;` in `truncate_node()`, duplicate `void f2fs_flush_inline_data(...)` declaration text, and a duplicated `/*` in `remove_nats_in_journal()`. These are build-risk signals in this subset.

## Test/build signals

Builds should cover node manager initialization, shrinkers, NAT bits, checkpoint flushing, writeback, fsync, compression-enabled readonly reads, and recovery helpers. Targeted runtime tests should create/delete many files to stress NID reuse, force checkpoint and NAT journal overflow, run fsync workloads followed by roll-forward recovery, truncate sparse and multi-level files, recover xattrs, and inject invalid NAT/node-footer faults. Tracepoints for truncate, writepage/writepages, dirty folios, and recovery-related node writes provide useful instrumentation.
