# Research: sources/linux/fs/stat.c

## Purpose
Implements generic VFS stat/statx/readlink system-call support and inode byte-count helpers. It converts internal `kstat` data to legacy and modern user ABI structures.

## Important APIs/Data Structures
- `generic_fillattr()`, `generic_fill_statx_attr()`, and `generic_fill_statx_atomic_writes()` populate `struct kstat` fields.
- `vfs_getattr_nosec()` and `vfs_getattr()` retrieve attributes with optional security permission checks.
- `vfs_fstat()`, `vfs_fstatat()`, `do_statx()`, and `do_statx_fd()` implement kernel-side stat paths.
- Copy helpers `cp_old_stat()`, `cp_new_stat()`, `cp_new_stat64()`, `cp_statx()`, and compat variants marshal data to userspace.
- `inode_add_bytes()`, `inode_sub_bytes()`, `inode_get_bytes()`, and `inode_set_bytes()` manage `i_blocks` plus `i_bytes`.

## Control Flow
Stat syscalls resolve a path or fd, call VFS getattr with request masks and flags, then copy the resulting `kstat` into the requested user ABI format with overflow checks. `statx` additionally handles mask validation, sync flags, mount id fields, direct I/O alignment, and atomic write fields. Readlink uses path lookup with no-follow semantics and calls `vfs_readlink()`.

## Dependencies
Depends on VFS path lookup, file descriptor lookup, security hooks, idmapping, uaccess, syscall macros, compat ABI structures, timestamp conversion, and inode locking for byte counters.

## Integration Points
Filesystems such as SquashFS participate by supplying inode fields and optional `getattr` operations; otherwise `generic_fillattr()` reads inode state. SquashFS stat results are shaped by inode setup in `inode.c` and filesystem stats from `statfs.c`/`super.c`.

## Risks
Legacy ABI conversions need overflow detection for device, inode, uid/gid, size, blocks, and times. Flag validation must reject invalid `AT_*` and statx masks. Byte-count helpers require `i_lock` in the public wrappers to maintain consistency.

## Test/Build Signals
Run stat, lstat, fstat, statx, readlink, and compat syscall tests across filesystems and idmapped mounts. Build coverage must include 32-bit/compat paths where configured.
