# Research: sources/linux/fs/afs/fs_operation.c

## Purpose
`fs_operation.c` owns the lifecycle for fileserver-directed AFS operations. It allocates operations, obtains vnode I/O locks, snapshots vnode and callback state, rotates through fileservers, calls protocol-specific RPC issue functions, runs success/failure callbacks, applies local directory edits, and releases all references.

## Important APIs and data structures
- `afs_alloc_operation()` creates and initializes `struct afs_operation`.
- `afs_begin_vnode_operation()` prepares vnode parameters and takes per-vnode I/O locks.
- `afs_wait_for_operation()` selects fileservers, issues AFS or YFS RPCs, waits for calls, and dispatches callbacks.
- `afs_put_operation()` runs cleanup and releases keys, volumes, server lists, inode refs, and more-file arrays.
- `afs_do_sync_operation()` is the common begin/wait/put wrapper.
- The local `struct afs_io_locker` queue implements a custom vnode I/O lock.

## Control flow
Allocation obtains or refs a key, refs the volume, records network/volume callback state, assigns a debug ID, and seeds the operation error to `-EDESTADDRREQ`. Begin optionally acquires one or two vnode I/O locks in address order, records each vnode FID, data version, callback break counter, lock state, and modification flag.

Wait loops through `afs_select_fileserver()`, chooses YFS issue when the selected server is marked YFS and an issue hook exists, otherwise issues AFS, waits for the call, collects error/abort/responded state, and rotates until no more server attempts remain. It then calls success, aborted, or failed hooks, releases I/O locks, and finally calls `edit_dir` on successful operations. Put runs per-operation cleanup and releases all held resources.

## Dependencies
This file depends on `internal.h`, AFS operation and vnode structures, server rotation, call wait helpers, volume/key reference management, and lock/wait primitives. Higher-level files provide the `afs_operation_ops` tables consumed here.

## Integration points
Almost every file in this group builds operations and passes them through this lifecycle: directory mutations, fetch status/data, setattr, file locks, silly rename/unlink, and RPC stubs. Server selection integrates with `fs_probe.c` through endpoint state and address preference updates. Directory editing callbacks rely on `afs_wait_for_operation()` invoking `edit_dir` only after RPC success and I/O-lock release.

## Risks
The custom I/O lock must handle interruption and two-vnode ordering without deadlocks. `afs_do_sync_operation()` does not check the boolean result from begin before waiting, so callers rely on begin setting stop/error state on interruption. Success callbacks run before `edit_dir`, and edit callbacks run after locks are dropped, so they must use their own directory validation locks. Resource cleanup depends on correct `put_vnode`, `more_files`, and modification flags.

## Test/build signals
Build signals include all operation users resolving `afs_alloc_operation`, `afs_begin_vnode_operation`, `afs_wait_for_operation`, and `afs_put_operation`. Runtime signals include correct failover between fileservers, YFS/AFS dispatch selection, no stuck `AFS_VNODE_IO_LOCK` bit after interrupted operations, cleared `AFS_VNODE_MODIFYING` after puts, and preferred address updates after successful responses.
