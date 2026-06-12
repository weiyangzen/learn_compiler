# Research: sources/linux/fs/nfs/unlink.c

## Purpose
This file implements NFS asynchronous unlink and "sillyrename" behavior. It prevents open-but-unlinked files from disappearing on stateless NFS servers by renaming them to hidden `.nfs...` names and unlinking them after the final reference is dropped.

## Important APIs/data structures
- `nfs_sillyrename` performs hidden rename setup and waits for the rename RPC result.
- `nfs_complete_unlink` starts the deferred unlink when the dentry is finally put.
- `nfs_async_rename` starts generic asynchronous rename RPCs.
- `struct nfs_unlinkdata` and `struct nfs_renamedata` carry RPC arguments, results, credentials, dentries, and completion callbacks.
- `nfs_unlink_ops` and `nfs_rename_ops` provide SunRPC async callbacks.

## Control flow
`nfs_sillyrename` creates a unique `.nfs` target from fileid and counter, queues deferred unlink data on the original dentry, launches an async rename to the hidden target, waits for completion unless interrupted, and moves the dentry on success. Later, `nfs_complete_unlink` removes the renamed marker, returns delegation/writeback as needed, and calls `nfs_call_unlink` to allocate or transfer a parallel lookup dentry before launching async REMOVE. RPC completion calls protocol-specific `unlink_done` or `rename_done`, with restart support when those callbacks request it.

## Dependencies
The file depends on dcache locking and parallel lookup, SunRPC async tasks, NFS protocol operation callbacks, NFS inode revalidation, superblock active reference helpers, lockd/delegation integration, fsnotify-visible dentry behavior, and NFS tracepoints.

## Integration points
Common VFS unlink/rename paths call into `nfs_sillyrename` when a file still has references. Protocol-specific files such as `proc.c` supply unlink/rename setup, prepare, and done callbacks. `write.c` is indirectly involved when delegations are returned and outstanding writes must be flushed.

## Risks
Dentry state is delicate: `DCACHE_NFSFS_RENAMED` and `d_fsdata` multiplex sillyrename state and cached devname storage. Races with lookup can transfer unlink data to an alias. If rename completion is interrupted, the final result is unknown and both old and hidden dentries are dropped for later lookup. Superblock active references must be balanced by RPC release callbacks.

## Test/build signals
Runtime validation should unlink open files on NFSv2/v3/v4, verify hidden `.nfs` cleanup after close, exercise rename failures and signal interruption, race lookup with sillyrename, and test stale inode cleanup. Tracepoints `trace_nfs_sillyrename_unlink` and `trace_nfs_async_rename_done` indicate key transitions.
