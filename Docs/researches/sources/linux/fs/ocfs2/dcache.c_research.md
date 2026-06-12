# Research: sources/linux/fs/ocfs2/dcache.c

## Purpose
`dcache.c` implements OCFS2 dentry cache validation and cluster dentry lock attachment. It keeps VFS dentries synchronized with distributed directory changes by attaching local dentries to OCFS2 lock resources and invalidating stale aliases when remote unlink/rename activity is observed.

## Important APIs/Data Structures
- `ocfs2_dentry_attach_gen()` stores the parent directory lock generation in a negative dentry's `d_fsdata`.
- `ocfs2_dentry_revalidate()` is the `.d_revalidate` callback. It validates negative dentries by generation, rejects deleted/orphaned/bad inodes, and requires positive dentries to have dentry lock data.
- `ocfs2_find_local_alias()` searches an inode alias list for a dentry with matching parent block number and optional unhashed skip.
- `ocfs2_dentry_attach_lock()` attaches a positive dentry to a shared `struct ocfs2_dentry_lock`, creating or reusing an alias lock resource.
- `ocfs2_dentry_lock_put()` decrements the shared dentry lock refcount and drops the cluster lock resource when the last alias is gone.
- `ocfs2_dentry_move()` wraps rename-time `d_move()` while updating the dentry lock for cross-directory moves.
- `ocfs2_dentry_ops` exports the VFS dentry operations for OCFS2.

## Control Flow
- Negative lookup attaches a parent directory generation. Revalidation later compares that saved generation with `ip_dir_lock_gen`; mismatch invalidates the negative dentry.
- Positive revalidation rejects root/bad/deleted/orphaned inodes and returns invalid if `d_fsdata` was never populated with a dentry lock.
- Attach flow first ignores pure negative dentries, clears stale negative generation data when converting to positive, checks for an existing local alias with the same parent, and either reuses that alias lock or allocates a new `ocfs2_dentry_lock`.
- Newly attached locks are taken briefly in PR mode via `ocfs2_dentry_lock()`/`ocfs2_dentry_unlock()` so this node will receive downconvert notifications.
- `ocfs2_dentry_iput()` is the `.d_iput` callback. It releases the OCFS2 dentry lock, warns on unexpected missing lock data, and then drops the inode.
- Cross-directory rename drops the old lock reference, clears `d_fsdata`, attaches a lock for the new parent block, and finally calls `d_move()`.

## Dependencies
- VFS dentry/inode APIs, alias iteration, dentry locks, and `dget_dlock()`.
- OCFS2 inode and superblock helpers (`OCFS2_I`, `OCFS2_SB`) and inode flags such as `OCFS2_INODE_DELETED`.
- OCFS2 distributed lock helpers from `dlmglue.h` and lock resource lifetime helpers.
- Global `dentry_attach_lock` serializes attaching/detaching shared lock structures around asynchronous dput/prune behavior.

## Integration Points
- Lookup/namei paths call `ocfs2_dentry_attach_gen()` for negative dentries and `ocfs2_dentry_attach_lock()` for successful lookups.
- DLM glue uses the dentry lock resources initialized here to send notifications that force stale local dentries to be unhashed/deleted.
- Rename code calls `ocfs2_dentry_move()` while parent directory locks are held.
- VFS invokes `ocfs2_dentry_ops` for dentry revalidation and final inode put.

## Risks
- `dentry->d_fsdata` has two meanings: generation number for negative dentries and pointer to `ocfs2_dentry_lock` for positive dentries. Transition bugs can corrupt interpretation.
- Alias reuse depends on parent block number matching; hard links in different directories must not share a dentry lock.
- Lock attach assumes parent directory semaphore and parent cluster lock are held by callers. Calling without those locks risks races with remote unlink/rename.
- Error handling after taking the PR dentry lock must manually undo allocations because failed lookup paths may not call `d_instantiate()`.
- Missing dentry lock data on an unhashed/disconnected dentry is tolerated, but unexpected missing data on normal positive dentries is logged as an error.

## Test/Build Signals
- Build requires the OCFS2 dentry operations signature to match the kernel VFS API.
- Behavioral coverage should include negative dentry invalidation after parent directory generation changes, positive revalidation after inode deletion/nlink zero, hard-link alias reuse, cross-directory rename, and final dput releasing the last dentry lock.
- Cluster tests should verify remote unlink/rename triggers dentry lock downconvert behavior without stale dentries surviving lookup.
