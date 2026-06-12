# Research: sources/linux/include/trace/events/filelock.h

## Purpose
This header defines the `filelock` trace system for VFS lock-context allocation, POSIX/OFD/flock lock operations, lease break/delete/timeout operations, lease addition, and lease conflict checks.

## Important APIs/data structures
Tracepoints use `struct inode`, `struct file_lock_context`, `struct file_lock`, `struct file_lease`, `struct file_lock_core`, and `fl_owner_t`. Helper printers decode `FL_POSIX`, `FL_FLOCK`, `FL_DELEG`, `FL_ACCESS`, `FL_EXISTS`, `FL_LEASE`, `FL_CLOSE`, `FL_SLEEP`, pending downgrade/unlock flags, `FL_OFDLCK`, `FL_RECLAIM`, and lock types `F_RDLCK`, `F_WRLCK`, `F_UNLCK`. Events include `locks_get_lock_context`, `posix_lock_inode`, `fcntl_setlk`, `locks_remove_posix`, `flock_lock_inode`, `break_lease_noblock`, `break_lease_block`, `break_lease_unblock`, `generic_delete_lease`, `time_out_leases`, `generic_add_lease`, and `leases_conflict`.

## Control flow
Lock operation events share `filelock_lock`, which snapshots inode device/inode number, lock pointer, blocker, owner, pid, flags, type, byte range, and return code. Lease events share `filelock_lease`, which records lease pointer, blocker, owner, flags, type, and break/downgrade times. `generic_add_lease` additionally records inode read/write/reference counts. `leases_conflict` records both lease and breaker flags/types plus the conflict result.

## Dependencies
The header includes `<linux/tracepoint.h>`, `<linux/fs.h>`, `<linux/device.h>`, and `<linux/kdev_t.h>`. It depends on VFS inode counters, file-lock core fields, lease fields, `MAJOR/MINOR`, and trace symbolic/flag printers.

## Integration points
VFS file locking and lease code can emit these events to debug lock acquisition, removal, blocking, break, timeout, and conflict behavior. They are useful for local filesystems, network filesystems, and applications with complex advisory-lock interactions.

## Risks
Some event paths allow nullable lock pointers and defensively write zero/null fields; consumers must handle those records. Raw pointer fields are correlation aids but not stable identifiers across boots. Locking paths can be hot for some workloads, so full tracing may be high volume.

## Test/build signals
Build VFS file-locking code with tracing to catch field drift. Runtime checks can enable `filelock:*` and run POSIX locks, OFD locks, flock locks, lease add/break/delete/timeout, conflicting readers/writers, and removal paths; output should include expected inode, range, type, flags, and return values.
