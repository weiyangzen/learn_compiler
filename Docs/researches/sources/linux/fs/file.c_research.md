# Research: sources/linux/fs/file.c

## Purpose
This file manages per-process file descriptor tables and descriptor-facing file references. It implements allocation, duplication, installation, lookup, closing, close-on-exec, `close_range()`, `dup*()` syscalls, fd receiving, and fd iteration.

## Important APIs/Data Structures
Core structures are `struct files_struct`, `struct fdtable`, fd bitmaps (`open_fds`, `close_on_exec`, `full_fds_bits`), and `struct file` references. Important APIs include `dup_fd()`, `put_files_struct()`, `get_unused_fd_flags()`, `put_unused_fd()`, `fd_install()`, `close_fd()`, `file_close_fd_locked()`, `fget()`, `fget_raw()`, `fdget()`, `fdget_pos()`, `replace_fd()`, `receive_fd()`, `f_dupfd()`, and `iterate_fd()`.

## Control Flow
Fd allocation starts in `alloc_fd()`: it locks `current->files`, finds a free slot with `find_next_fd()`, expands the fdtable if needed, marks the slot open, and returns the reserved fd. The caller later publishes the `struct file *` with `fd_install()`, which uses an RCU fast path unless a resize is in progress.

Fdtable expansion uses `alloc_fdtable()`, `expand_files()`, and `expand_fdtable()`. New tables copy file pointers and bitmaps, then publish through `rcu_assign_pointer()`. Cloning with `dup_fd()` creates a new `files_struct`, optionally punching a hole for `close_range(..., CLOSE_RANGE_UNSHARE)`.

Lookup uses RCU-safe reference acquisition in `__fget_files_rcu()` and `__get_file_rcu()`, checking for SLAB reuse and fdtable replacement after incrementing the file ref. Close paths clear the slot under `file_lock`, update open bitmaps and `next_fd`, then call `filp_close()` outside the lock.

## Dependencies
The implementation relies on RCU, spinlocks, wait queues, bitops, resource limits, file reference helpers, task locking, socket receive hooks, and local VFS internals.

## Integration Points
Syscalls in this file are `close_range`, `dup`, `dup2`, and `dup3`. It exports fd operations used by open, exec, SCM_RIGHTS, pidfd, procfs, and other kernel subsystems that need stable `struct file` references.

## Risks
Main risks are races between fd allocation and installation, fdtable resizing, descriptor replacement, speculative out-of-bounds lookup, and reused `struct file` objects. The file uses locks for mutation, RCU and reference revalidation for lookups, nospec masking for fd indexes, and returns `-EBUSY` for a dup race into an allocated-but-uninstalled slot.

## Test/Build Signals
Build signals include exported symbols for fd consumers and syscall table references. Runtime signals include `-EMFILE` for per-process limits, `-EBADF` for invalid descriptors, `-EINVAL` for bad flags or ranges, and `-EBUSY` for the dup race guard. Stress tests should cover multithreaded open/close/dup, `close_range()` unshare, and shared `files_struct` behavior.
