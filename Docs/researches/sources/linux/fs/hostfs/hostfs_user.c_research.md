# Research: sources/linux/fs/hostfs/hostfs_user.c

## Purpose
This file implements the UML host-side syscall wrappers used by hostfs. It converts libc/syscall results into hostfs structs and negative errno returns for the kernel-facing hostfs code.

## Important APIs and Data Structures
`statx_to_hostfs()` converts `struct statx` into `struct hostfs_stat`. Exported helpers include `stat_file()`, `access_file()`, `open_file()`, directory wrappers, `read_file()`, `write_file()`, `lseek_file()`, `fsync_file()`, `file_create()`, `set_attr()`, namespace operation wrappers, `rename2_file()`, and `do_statfs()`.

## Control Flow
Most functions call a single host syscall or libc wrapper and return `-errno` on failure. `stat_file()` uses `statx()` with `AT_SYMLINK_NOFOLLOW` and optional `AT_EMPTY_PATH` for fd-based stat. `set_attr()` applies chmod, chown, truncate, and timestamp changes, using fd-based syscalls when an fd is available and refreshing atime/mtime values when requested. `rename2_file()` uses `SYS_renameat2` when available and reports unsupported flags as `-EINVAL`.

## Dependencies
The file depends on libc headers for POSIX file, directory, stat, time, link, and statfs APIs; Linux syscall numbers for renameat2; UML `os_makedev()`; and `hostfs.h` for shared structs and prototypes.

## Integration Points
`hostfs_kern.c` calls these wrappers for all host filesystem effects. `hostfs_user_exp.c` exports their symbols in GPL form for the UML build.

## Risks
The wrappers expose the permissions and semantics of the host process directly to the UML guest. Timestamp handling uses microsecond `utimes`/`futimes`, so nanoseconds from VFS attributes are truncated. `close_file()` expects a pointer to an fd, matching how the kernel side stores descriptors. `rename2_file()` has architecture-specific syscall-number fallbacks.

## Test and Build Signals
Build signals include successful UML compilation against available libc and syscall definitions. Runtime signals include accurate statx metadata including birth time when available, correct negative errno propagation, fd and path variants of setattr, directory iteration offsets, rename flags, and statfs field conversion.
