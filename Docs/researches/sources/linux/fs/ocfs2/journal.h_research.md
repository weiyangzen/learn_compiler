# Research: sources/linux/fs/ocfs2/journal.h

## Purpose
Defines OCFS2 journaling state, transaction APIs, recovery entry points, metadata journal access helpers, transaction credit calculations, checkpoint helpers, and ordered-data wrappers.

## Important APIs/data structures
- `enum ocfs2_journal_state` describes free, loaded, and shutdown journal states.
- `struct ocfs2_recovery_map` stores node numbers queued for recovery.
- `struct ocfs2_journal` stores JBD2 journal pointer, journal inode and dinode buffer, transaction count, transaction id, barrier, checkpoint wait queue, localalloc cleanup list, and recovery work item.
- Inline transaction-id helpers include `ocfs2_inc_trans_id()`, `ocfs2_set_ci_lock_trans()`, `ocfs2_ci_fully_checkpointed()`, `ocfs2_ci_is_new()`, and `ocfs2_ci_set_new()`.
- Public APIs cover recovery initialization, journal lifecycle, transaction start/commit/extend, metadata access, dirtying, and credit computation.
- Credit macros and inline calculators estimate maximum metadata buffers for inode updates, quotas, suballocators, localalloc window moves, directory operations, orphan operations, xattrs, refcount trees, extent expansion, symlinks, and group allocation.

## Control flow
Callers start a transaction with a positive credit count, obtain journal access for each metadata buffer with the type-specific helper, modify the buffer, call `ocfs2_journal_dirty()`, and commit. Checkpoint callers wake the commit thread and wait until metadata-cache transaction ids are older than the journal transaction id. Ordered-data helpers register inode byte ranges or truncates with JBD2.

## Dependencies
The header includes Linux FS and JBD2 headers and relies on OCFS2 superblock, inode, metadata cache, extent-list, quota, and feature helpers supplied by including files.

## Integration points
Included by most OCFS2 metadata-changing modules: inode, localalloc, move-extents, directory, allocation, truncate-log, xattr, refcount, quota, and ioctl code. Recovery entry points are used by mount, heartbeat, and unmount paths. Credit calculators are part of the contract between high-level operations and lower-level allocation/journal code.

## Risks
Credit macros are conservative estimates; underestimating credits can force transaction restarts in unsafe lock contexts or fail operations. Checkpoint helpers assume the metadata cache's `ci_last_trans` is updated under the transaction barrier. System file inodes are treated as never new, which is important during early mount before journal state is fully initialized. The comments emphasize that `journal_dirty` without prior access is invalid.

## Test/build signals
Build all OCFS2 metadata paths to catch credit helper and prototype drift. Runtime coverage should include metadata-heavy operations such as create, unlink, rename, truncate, reflink/refcount updates, directory indexing, quota writes, localalloc window movement, and recovery checkpoints after lock downconversion.
