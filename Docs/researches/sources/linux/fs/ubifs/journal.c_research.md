# Research: sources/linux/fs/ubifs/journal.c

## Purpose
`journal.c` implements UBIFS journal mutation operations. It writes data, inode, directory-entry, rename, truncate, and xattr nodes into multi-headed journal buds, updates the TNC to point at newly written nodes, manages orphan side effects, and preserves atomicity across unclean reboots by writing grouped node sequences.

## Important APIs and Data Structures
- `reserve_space()`, `make_reservation()`, `release_head()`, and `finish_reservation()` coordinate journal-head locking, commit locking, GC, commit retries, and fairness queuing for space reservation.
- `write_head()` writes a prepared grouped buffer to a journal head and optionally synchronizes the write-buffer.
- `ubifs_jnl_update()` writes a dent/xent node, child inode node, and parent/host inode node for create, unlink, rmdir, and xattr entry updates.
- `ubifs_jnl_write_data()` writes compressed and optionally encrypted data nodes to `DATAHD`.
- `ubifs_jnl_write_inode()` flushes one inode, including special handling for deletion and xattr-host cleanup.
- `ubifs_jnl_delete_inode()` removes an inode using either TNC-only deletion or a deletion inode depending on commit number and xattrs.
- `ubifs_jnl_xrename()` and `ubifs_jnl_rename()` implement atomic rename variants by writing grouped dent and inode updates.
- `ubifs_jnl_truncate()` writes truncation records, updates the inode, optionally rewrites the last partial data node, and removes truncated ranges from TNC.
- `ubifs_jnl_delete_xattr()` and `ubifs_jnl_change_xattr()` update xattr entries and host/xattr inode nodes.
- Helper data structures include on-flash `ubifs_ino_node`, `ubifs_dent_node`, `ubifs_data_node`, `ubifs_trun_node`, `union ubifs_key`, and per-inode `struct ubifs_inode`.

## Control flow
Every journal operation first computes exact node lengths, including 8-byte alignment and optional auth-node space, then reserves journal space before allocating sequence numbers. Reservation takes the commit read lock and journal-head write-buffer mutex, tries existing head space, finds free space, invokes GC if needed, and runs commit on `-EAGAIN`. After many retries it serializes reserving tasks through `reserve_space_wq` to avoid starvation.

Mutation functions pack one or more UBIFS nodes into a contiguous group, mark group boundaries with `ubifs_prep_grp_node()`, compute node hashes, and then call `write_head()`. Once the write-buffer is released, they update the TNC with new locations or removals, add dirty accounting for deletion/truncation/auth nodes, update orphan lists when last references disappear, finish the reservation, update synced inode sizes, and mark UBIFS inodes clean.

Data writes choose compression based on inode flags, optionally encrypt the compressed payload, prepare a data node, write through `DATAHD`, add inode tracking to the write-buffer, and update the TNC for the data key.

Rename and xrename construct all affected dent and inode nodes as one atomic group. Truncate optionally looks up, decompresses/decrypts, shortens, recompresses/reencrypts, and rewrites the final partial data node before removing the now-invalid key range.

Error paths release journal heads, finish reservations, undo newly added orphan records where possible, free buffers, and put UBIFS into read-only mode after media/TNC consistency errors.

## Dependencies
- Uses write-buffer and node-preparation APIs from `io.c`.
- Uses key helpers from `key.h` for inode, dent, xent, data, truncation, and range keys.
- Uses GC/log/lprops allocation helpers through `ubifs_find_free_space()`, `ubifs_garbage_collect()`, `ubifs_add_bud_to_log()`, and `ubifs_return_leb()`.
- Uses TNC operations: add, add-by-name, remove-by-name, remove double-hash, remove inode, lookup, next entry, and remove range.
- Uses orphan management: `ubifs_add_orphan()`, `ubifs_delete_orphan()`, and commit numbers.
- Uses compression, encryption, authentication hashing, VFS inode state, folios, and dirty inode budgeting.

## Integration points
- This is the primary write path for directory operations, file data writeback, inode writeback, truncate, rename, and xattr updates.
- Commit and recovery rely on grouped journal writes: either all nodes in an operation replay or recovery drops the incomplete group.
- Fsync/sync semantics integrate through synchronous inode checks, `ubifs_wbuf_add_ino_nolock()`, write-buffer syncs, and host-inode-last ordering for xattrs.
- TNC integration makes journal nodes immediately visible to lookup while leaving commit to later index the buds.
- Orphan integration ensures deleted-but-open inodes and overwritten whiteouts are cleaned safely across commits and crashes.

## Risks
- Length, alignment, and auth-node calculations must exactly match what gets written; otherwise following nodes or TNC offsets will be wrong.
- Reservation/commit/GC retry loops are correctness-critical; incorrect budgeting can lead to `-ENOSPC` despite promised space.
- Atomicity depends on grouped node ordering, especially host inode last for xattrs and parent inode updates after dent nodes.
- Orphan handling has many conditional paths around last references, commit numbers, xattrs, whiteouts, and deletion rollback.
- Error paths must not leave the journal head locked or the commit semaphore held; most consistency failures intentionally switch to read-only mode.
- Compression/encryption truncation paths must keep original block keys and sizes consistent after re-encoding partial data nodes.

## Test/build signals
- Build coverage should include UBIFS with compression, encryption, authentication, xattrs, rename whiteouts, and compat filesystem features.
- Functional tests should cover create/unlink/rmdir, fsync, data writeback, inode writeback, delete-after-commit, same-parent and cross-parent rename, exchange rename, truncate with holes and partial blocks, and xattr create/change/delete.
- Stress tests should force GC and commit during journal reservation, concurrent writers over 32 retries, and near-full filesystems.
- Recovery tests should inject power cuts after partial grouped writes, after orphan creation, after TNC update failures, and during truncation/rename groups.
