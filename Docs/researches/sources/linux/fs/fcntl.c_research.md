# Research: sources/linux/fs/fcntl.c

## Purpose
`fcntl.c` implements the generic Linux `fcntl()` and `fcntl64()` system calls, file owner management for async notification, read/write lifetime hints, leases/delegations dispatch, compatibility lock translation, and fasync list support.

## Important APIs/Data Structures
- `setfl()` validates and updates mutable file status flags.
- `file_f_owner_allocate()`, `__f_setown()`, `f_setown()`, `f_getown()`, and related helpers manage `struct fown_struct`.
- `do_fcntl()` is the main command dispatcher.
- `check_fcntl_cmd()` limits which commands are valid on `FMODE_PATH` files.
- Compat helpers translate `struct compat_flock` and `struct compat_flock64`.
- `send_sigio()` and `send_sigurg()` deliver async IO and urgent signals.
- `fasync_helper()`, `fasync_insert_entry()`, `fasync_remove_entry()`, and `kill_fasync()` manage RCU-protected fasync lists.

## Control Flow
The syscall path obtains the file from the fd table, rejects invalid descriptors and most operations on path-only files, runs `security_file_fcntl()`, then dispatches through `do_fcntl()`. The dispatcher handles descriptor duplication, close-on-exec flags, file flags, POSIX/OFD locks, ownership, signal selection, leases, dnotify, pipe sizing, memfd seals, rw hints, and delegations.

Async owner setup allocates `f_owner` lazily, resolves pid or process group under RCU, and stores credentials for later permission checks. Signal delivery reads the owner lock, checks recipient credentials and LSM permissions, queues a real-time signal when configured, and falls back to SIGIO when queueing fails or no signum is set.

## Dependencies
This file depends on core VFS file structures, fd lookup, file locks, pipes, memfd, dnotify, leases/delegations, security hooks, pid namespaces, signals, RCU, user-copy helpers, and slab caches. It includes `internal.h` for filesystem-internal helpers.

## Integration Points
Device drivers and filesystems use `fasync_helper()` and `kill_fasync()` for async notification. File operations can provide `check_flags` and `fasync` hooks used by `F_SETFL`. Locking commands integrate with the file-locking subsystem, while pipe and memfd commands delegate to their specialized implementations.

## Risks
Flag changes must preserve immutable append-only and `O_NOATIME` permission rules. `F_GETOWN` can return negative process-group ids, requiring `force_successful_syscall_return()`. Compat lock conversion can overflow legacy offsets. Fasync state must keep `FASYNC` exactly synchronized with list membership under both file and global locks. Signal delivery must avoid leaking invalid poll reasons and must honor credential checks.

## Test/Build Signals
There are no local tests in this file. Signals come from syscall tests for descriptor flags, status flags, locks, owner/pgrp signal delivery, leases, pipe sizing, memfd seals, rw hints, compat fcntl paths, and async notification. Build signal includes `module_init(fcntl_init)` creating the `fasync_cache` and exported symbols used by drivers/filesystems.
