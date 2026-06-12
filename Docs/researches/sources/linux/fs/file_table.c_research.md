# Research: sources/linux/fs/file_table.c

## Purpose
This file allocates, initializes, accounts, and releases `struct file` objects. It owns the `filp` caches, global file count accounting, file-related sysctls, pseudo-file allocation, backing-file allocation, and final `fput()` teardown.

## Important APIs/Data Structures
Important APIs include `alloc_empty_file()`, `alloc_empty_file_noaccount()`, `alloc_empty_backing_file()`, `alloc_file_pseudo()`, `alloc_file_pseudo_noaccount()`, `alloc_file_clone()`, `fput()`, `__fput_sync()`, `fput_close_sync()`, `fput_close()`, `flush_delayed_fput()`, `files_init()`, and `files_maxfiles_init()`. Key structures are `struct file`, `struct backing_file`, `struct files_stat_struct`, and the `nr_files` percpu counter.

## Control Flow
Allocation starts with `alloc_empty_file()` or a no-account variant. `init_file()` assigns credentials, security state, locks, flags, modes, read-ahead state, error cursors, and initializes `f_ref` last for `SLAB_TYPESAFE_BY_RCU` safety. Path-based file construction then uses `file_init_path()` to attach path, inode, mapping, fops, modes, and read counts.

Release starts when `fput()` drops the last reference. `__fput_deferred()` schedules task work for userspace-return cleanup or falls back to delayed work for interrupt/kernel-thread contexts. `__fput()` performs close notification, eventpoll cleanup, locks removal, LSM release, fasync shutdown, filesystem `release`, cdev put, fops put, owner/access cleanup, dentry and mount puts, and final cache free.

## Dependencies
The file depends on slab caches, percpu counters, sysctl/proc support, credentials, security hooks, fsnotify, eventpoll, file locks, task work, mounts, dentries, cdevs, and local VFS internals.

## Integration Points
Open paths consume allocation helpers, fd code consumes `fput()`, pseudo files use `alloc_file_pseudo*()`, overlay/backing users use `alloc_empty_backing_file()`, and `/proc/sys/fs/file-*` sysctls expose accounting and limits.

## Risks
Risks include file-count limit bypass, freeing RCU-reused objects too early, delayed final puts in kernel threads, security state leaks, and unbalanced mount writer accounting. The code separates accounted/no-account files, initializes refs last, and documents synchronous fput usage as exceptional.

## Test/Build Signals
Build signals include cache creation in `files_init()` and sysctl registration when enabled. Runtime signals include `-ENFILE` when `file-max` is reached, `-ENOMEM` for cache allocation failures, delayed fput flushing for boot/initramfs correctness, and `file-nr`, `file-max`, and `nr_open` sysctl visibility.
