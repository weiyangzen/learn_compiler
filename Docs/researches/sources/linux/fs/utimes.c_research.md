# Research: sources/linux/fs/utimes.c

## Purpose
`utimes.c` implements the VFS timestamp update syscalls: `utimensat`, legacy `futimesat`, `utimes`, `utime`, and 32-bit time compatibility variants. It translates user ABI timestamp formats into `timespec64`, validates `UTIME_NOW` and `UTIME_OMIT`, resolves either a path or file descriptor target, and applies timestamp changes through `notify_change()`.

## Important APIs/data structures
The central API is `vfs_utimes(const struct path *path, struct timespec64 *times)`, exported GPL for in-kernel callers. `do_utimes()` dispatches between path and fd operation, `do_utimes_path()` performs name lookup with `AT_SYMLINK_NOFOLLOW` and `AT_EMPTY_PATH` handling, and `do_utimes_fd()` updates by file descriptor. The primary data structure is `struct iattr newattrs`, whose `ia_valid` flags encode `ATTR_ATIME`, `ATTR_MTIME`, `ATTR_CTIME`, `ATTR_TOUCH`, `ATTR_TIMES_SET`, and explicit `ATTR_*_SET` state.

## Control flow
Syscall wrappers copy user-provided timestamp arrays, reject malformed nanosecond or microsecond values, and short-circuit when both timestamps are `UTIME_OMIT`. `do_utimes()` selects fd mode when `filename == NULL` and `dfd` is not `AT_FDCWD`; otherwise it resolves a path. `vfs_utimes()` validates nanoseconds, converts "both now" into a `NULL` time request, takes a mount write reference, builds `iattr`, locks the inode, calls `notify_change()`, and handles delegated inode break/retry before dropping the mount write reference.

## Dependencies
The file depends on VFS path lookup, fd lifetime helpers, mount write accounting, inode locking, delegation breaking from file locking, user copy helpers, and time ABI conversion helpers. Compatibility code is conditionally compiled by `__ARCH_WANT_SYS_UTIME`, `CONFIG_COMPAT_32BIT_TIME`, and `__ARCH_WANT_SYS_UTIME32`.

## Integration points
Filesystems receive the final timestamp operation via `notify_change()` and their `setattr` implementations. LSMs and permission checks are reached through the normal attribute-change path. System call tables bind the `SYSCALL_DEFINE*` functions to userspace ABIs, while in-kernel callers can use exported `vfs_utimes()`.

## Risks
Timestamp validation differs by ABI: legacy timeval syscalls reject microseconds outside `[0, 999999]` and must not accept `UTIME_NOW`/`UTIME_OMIT` sentinel values that only belong to `utimensat`. Path lookup must retry stale dentries with `LOOKUP_REVAL`. Delegation handling must avoid returning before conflicting leases are broken. `AT_EMPTY_PATH` and `AT_SYMLINK_NOFOLLOW` flag validation is user-visible and must stay consistent with VFS lookup semantics.

## Test/build signals
Useful tests cover `utimensat()` with explicit times, `NULL` times, both `UTIME_OMIT`, mixed omit/now, symlink no-follow, empty path, fd mode, invalid flags, invalid nanoseconds, and stale lookup retry behavior. Legacy and compat syscall builds depend on architecture config, so 32-bit time conversion should be compile-tested on compat-enabled architectures.
