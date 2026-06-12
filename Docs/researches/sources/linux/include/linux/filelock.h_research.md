# Research: sources/linux/include/linux/filelock.h

## Purpose
This header defines the kernel file-locking, lease, delegation, and lock-manager interface used by VFS and network filesystems.

## Important APIs/Data Structures
Flag constants include `FL_POSIX`, `FL_FLOCK`, `FL_LEASE`, `FL_SLEEP`, `FL_OFDLCK`, and `FILE_LOCK_DEFERRED`. `struct file_lock_core` holds shared lock list/blocking/wait/owner/file state. `struct file_lock` adds byte-range and filesystem/lock-manager callbacks. `struct file_lease` adds fasync and lease-break timing. `struct file_lock_context` stores per-inode flock, POSIX, and lease lists. APIs cover fcntl locks, lease/delegation operations, `posix_lock_file`, `vfs_lock_file`, `vfs_cancel_lock`, lease breaking, notifier registration, and lock iteration.

## Control Flow
VFS fcntl/flock paths allocate or initialize locks, test for conflicts, enqueue blocked requests, wake waiters, and call filesystem or lock-manager callbacks. Lease paths break or downgrade leases before conflicting opens or writes.

## Dependencies
It includes `linux/fs.h` and `linux/nfs_fs_i.h`, and relies on list, hlist, waitqueue, fasync, inode, file, net, and seq-file types.

## Integration Points
Local filesystems, NFS/NLM, AFS, Ceph, pNFS layouts, delegation handling, `/proc/locks`, and fcntl syscall code integrate through this header.

## Risks
Lock ordering, owner identity, async lock completion, and lease break timing are concurrency-sensitive. Incorrect callbacks or list handling can deadlock, lose wakeups, or violate POSIX/OFD lock semantics.

## Test/Build Signals
Build signals include `CONFIG_FILE_LOCKING` and filesystem/network lock-manager builds. Runtime signals include POSIX/OFD/flock tests, lease break tests, blocked-lock wakeups, network filesystem recovery, and `/proc/locks` consistency.
