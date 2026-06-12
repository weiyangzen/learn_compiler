# Research: sources/linux/fs/open.c

## Purpose
This file implements core Linux VFS entry points for truncation, fallocate, access checks, directory/root changes, chmod/chown, opening, closing, and simple file-open helpers. It translates system-call arguments into VFS path/file operations, enforces permission and security hooks, coordinates write access against mounts and inodes, and exports helper APIs used by other kernel code.

## Important APIs and Data Structures
Important public helpers include `vfs_truncate()`, `do_truncate()`, `vfs_fallocate()`, `chmod_common()`, `chown_common()`, `vfs_fchmod()`, `vfs_fchown()`, `finish_open()`, `finish_no_open()`, `vfs_open()`, `dentry_open()`, `dentry_open_nonotify()`, `kernel_file_open()`, `build_open_how()`, `build_open_flags()`, `file_open_name()`, `filp_open()`, `file_open_root()`, `filp_close()`, `generic_file_open()`, `nonseekable_open()`, and `stream_open()`. The file also defines many syscall front ends with `SYSCALL_DEFINE*` and compat variants. Key data structures are `struct path`, `struct file`, `struct inode`, `struct iattr`, `struct open_how`, `struct open_flags`, and temporary `struct cred` overrides for `access()`.

## Control Flow
Truncate syscalls resolve a path or fd, validate file type and length, take mount/inode write access, break leases, run LSM and fsnotify permission checks, then call `notify_change()` through `do_truncate()`. Fallocate validates mode combinations, write permission, append/immutable/swapfile constraints, range overflow, and filesystem support before calling `file->f_op->fallocate()`. Access uses real credentials unless `AT_EACCESS` is requested, performs lookup, checks `inode_permission()`, and reports read-only mounts for write probes. Open syscalls normalize flags with `build_open_how()` and `build_open_flags()`, call namei open helpers, allocate fds, and eventually funnel into `do_dentry_open()`, which initializes file mappings, write counts, fsnotify/LSM checks, leases, fops, readahead state, direct-I/O capability, and huge-page-cache invalidation for writable opens. Close removes the fd first, flushes file operations and locks, then drops the final reference synchronously for user return.

## Dependencies
The file depends on name lookup, mount write accounting, inode permissions, fsnotify/fanotify/dnotify, LSM hooks, credentials, auditing, file locking, page cache, backing-file support, syscall compat helpers, idmapped mounts, and VFS internal open helpers from `internal.h`.

## Integration Points
It is the syscall-facing integration layer for many VFS operations. Filesystems participate through inode operations (`notify_change()`), file operations (`open`, `flush`, `fallocate`, `read_iter`, `write_iter`, `llseek`), address-space direct-I/O hooks, and lease/permission callbacks. Kernel users call exported helpers such as `filp_open()`, `dentry_open()`, `vfs_truncate()`, `vfs_fallocate()`, and `generic_file_open()`.

## Risks
Open-flag normalization must preserve historical syscall behavior while rejecting stricter `openat2()` inputs. Write-access accounting must be unwound exactly on failure paths. `access()` intentionally uses racy read-only checks because no write occurs. `do_dentry_open()` has many partially initialized cleanup states, including fops references, path references, write counts, and backing file mount write access. Close cannot restart after the fd table entry has been cleared, so restart errors are converted to `-EINTR`.

## Test and Build Signals
Build signals include syscall, compat syscall, VFS, fsnotify, LSM, mount-idmap, and file-locking coverage. Runtime signals include LTP/openat2/truncate/fallocate/chmod/chown/access tests, lease-break behavior, append/immutable/swapfile rejection, O_PATH handling, large-file checks on 32-bit paths, and clean fd close behavior under concurrent open/close races.
