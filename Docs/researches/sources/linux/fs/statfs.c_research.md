# Research: sources/linux/fs/statfs.c

## Purpose
Implements VFS statfs/fstatfs/ustat system-call support, translating filesystem `kstatfs` data into native and compat user ABI structures.

## Important APIs/Data Structures
- `vfs_statfs()` calls filesystem `statfs` and fills mount/superblock flags.
- `vfs_get_fsid()` exposes filesystem ids.
- `user_statfs()` and `fd_statfs()` resolve pathname or fd inputs.
- `do_statfs_native()` and `do_statfs64()` copy `kstatfs` to user formats with overflow checks.
- Compat helpers handle `compat_statfs`, `compat_statfs64`, and `compat_ustat`.

## Control Flow
Path/fd syscalls resolve a `struct path`, call `vfs_statfs()`, then marshal to the requested userspace layout. `calculate_f_flags()` combines mount and superblock state into `f_flags`. `ustat` looks up a superblock by device and calls its statfs operation.

## Dependencies
Depends on VFS path/fd lookup, mount flags, superblock flags, uaccess, syscall/compat macros, and filesystem `s_op->statfs`. SquashFS provides such an operation in `super.c`.

## Integration Points
`super.c`'s `squashfs_statfs()` feeds this generic layer for SquashFS mounts. User tools such as `df` and `stat -f` observe the marshaled values from this file.

## Risks
Native statfs conversion can fail with `-EOVERFLOW` if 64-bit filesystem values do not fit older structures. `ustat` is legacy and depends on device-to-superblock lookup. Flag calculation must reflect both mount-level and superblock-level read-only/sync/noexec semantics.

## Test/Build Signals
Run `statfs`, `fstatfs`, `statfs64`, `fstatfs64`, and compat tests on filesystems with large block/inode counts. For SquashFS, verify read-only flags, block counts, namelen, type magic, and fsid.
