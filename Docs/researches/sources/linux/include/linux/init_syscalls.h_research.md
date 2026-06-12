# Research: sources/linux/include/linux/init_syscalls.h

## Purpose
Declares init-only syscall-like VFS helpers used while constructing the initial root filesystem and namespace.

## Important APIs/Data Structures
Functions include `init_mount`, `init_umount`, `init_chdir`, `init_chroot`, `init_chown`, `init_chmod`, `init_eaccess`, `init_stat`, `init_mknod`, `init_link`, `init_symlink`, `init_unlink`, `init_mkdir`, `init_rmdir`, `init_utimes`, `init_dup`, and `init_pivot_root`.

Representative prototypes/inlines: `int __init init_umount(const char *name, int flags);`; `int __init init_chdir(const char *filename);`; `int __init init_chroot(const char *filename);`; `int __init init_chown(const char *filename, uid_t user, gid_t group, int flags);`; `int __init init_chmod(const char *filename, umode_t mode);`; `int __init init_eaccess(const char *filename);`; `int __init init_stat(const char *filename, struct kstat *stat, int flags);`; `int __init init_mknod(const char *filename, umode_t mode, unsigned int dev);`; `int __init init_link(const char *oldname, const char *newname);`; `int __init init_symlink(const char *oldname, const char *newname);`.

## Control Flow
Kernel init code calls these wrappers instead of userspace syscalls to mount, populate, and switch root filesystems during boot.

## Dependencies
- No direct `#include` dependencies beyond the enclosing kernel include context are present in this header.

## Integration Points
Works with VFS types such as `struct kstat`, `struct file`, uid/gid/mode types, and `__init` lifetime annotations.

## Risks
These helpers are only valid during init. Paths and credentials are interpreted in the boot namespace context, so failures affect system startup rather than a recoverable process.

## Test/Build Signals
This report was produced from header-level inspection only. Build signals to watch are compile coverage for all including drivers, configuration combinations that select the conditional stubs, section/lifetime warnings for init-only annotations where present, and ABI-facing changes to exported names, struct layouts, sysfs attributes, netlink fields, or input/IIO event codes.
