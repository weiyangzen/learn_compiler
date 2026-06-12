# Research: sources/linux/fs/locks.c

## Purpose
`locks.c` is the generic Linux VFS file locking implementation. It supports BSD `flock`, POSIX record locks, open file description locks, leases, delegations/layout leases, blocking lock dependency tracking, deadlock detection, `/proc/locks` reporting, and exported helper APIs used by remote lock managers such as lockd.

## Important APIs and Data Structures
Important exported APIs include `locks_alloc_lock()`, `locks_alloc_lease()`, `locks_init_lock()`, `locks_copy_lock()`, `locks_release_private()`, `locks_delete_block()`, `posix_test_lock()`, `posix_lock_file()`, `lease_modify()`, `__break_lease()`, `lease_get_mtime()`, `generic_setlease()`, `vfs_setlease()`, `locks_lock_inode_wait()`, `vfs_test_lock()`, `vfs_lock_file()`, `locks_remove_posix()`, `locks_remove_file()`, `vfs_cancel_lock()`, and `vfs_inode_has_locks()`.

Key state includes per-inode `struct file_lock_context` lists (`flc_flock`, `flc_posix`, `flc_lease`), per-CPU global lock lists for `/proc/locks`, `blocked_hash` for deadlock detection by owner, `blocked_lock_lock`, slab caches for contexts/locks/leases, and lease sysctls `leases_enable` and `lease_break_time`.

## Control Flow
Lock requests are converted from userspace `flock`/`fcntl` structures into `struct file_lock`, checked by security hooks, and routed to filesystem-specific operations or generic logic. POSIX locking (`posix_lock_inode()`) first detects conflicts, optionally enqueues blocking requests under the conflicting lock, performs deadlock detection, then merges, splits, replaces, or deletes lock ranges for the same owner. FLOCK locking uses similar conflict and blocking machinery with file-pointer ownership.

Lease setup and breaking use `generic_setlease()`, `__break_lease()`, pending downgrade/unlock flags, fasync notifications, and timed waits. Cleanup paths remove POSIX/OFD, flock, and lease state on close. `/proc/locks` iterates per-CPU global lists while holding `file_rwsem` and `blocked_lock_lock` to display active and blocked lock trees.

## Dependencies
This file depends on VFS inode/file structures, file descriptor tables, security hooks, pid namespaces, sysctl, RCU, percpu rwsems, slab caches, tracepoints from `trace/events/filelock.h`, and optional procfs. It is a provider for lockd through exported APIs and `struct lock_manager_operations` callbacks stored in `file_lock.fl_lmops`.

## Integration Points
Remote lock managers integrate by setting `fl_lmops` for notify, grant, and owner refcount callbacks. Filesystems integrate through `file_operations->lock`, `->flock`, and `->setlease`; otherwise generic POSIX/FLOCK/lease paths are used. User API integration comes through `SYSCALL_DEFINE2(flock)` and fcntl helper functions. The procfs integration exposes global state for diagnostics.

## Risks
This is highly concurrency-sensitive. Correctness depends on lock ordering among per-inode `flc_lock`, global `blocked_lock_lock`, and `file_rwsem`. Blocking locks form dependency trees; wakeup, deadlock detection, and range splitting must preserve invariants. OFD locks intentionally bypass some deadlock detection. Lease breaking mixes signals, timers, notifier chains, and wait queues. The source also contains a suspicious extra closing brace after `locks_check_ctx_file_list()`, which would be a build-breaking signal if present in the active tree.

## Test and Build Signals
Build coverage should include procfs, sysctl, 32-bit flock64 paths, leases, and tracepoints. Runtime tests should exercise `flock`, `fcntl` POSIX locks, OFD locks, blocking waits, deadlock detection, lock range merge/split, close cleanup, lease grant/break/downgrade, `/proc/locks` display, and remote lock-manager async callbacks via `vfs_lock_file()` returning `FILE_LOCK_DEFERRED`.
