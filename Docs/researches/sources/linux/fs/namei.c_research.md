# Research: sources/linux/fs/namei.c

## Purpose

This file is the core VFS pathname, permission, open, link, unlink, mkdir, rename, and symlink implementation. It imports user and kernel path strings, performs RCU and refcounted path walks, enforces mount/idmap-aware permissions and hardening policies, calls filesystem inode operations for namespace mutations, and exports helper APIs used by filesystems and kernel subsystems.

## Important APIs and Data Structures

- `struct filename` allocation is managed by `filename_init()`, `getname_flags()`, `getname_uflags()`, `getname_kernel()`, delayed-name helpers, and `putname()`.
- `struct nameidata` carries path-walk state: current path, root, last component, lookup flags, sequence numbers, symlink stack, dirfd, and cached parent ownership/mode data.
- Permission APIs include `generic_permission()`, `inode_permission()`, `may_linkat()`, `may_delete_dentry()`, and `may_create_dentry()`.
- Path lookup APIs include `filename_lookup()`, `kern_path()`, `user_path_at()`, `vfs_path_lookup()`, and `vfs_path_parent_lookup()`.
- Single-component lookup helpers include `lookup_one()`, `lookup_one_unlocked()`, positive variants, and no-permission variants.
- Directory operation bracketing APIs include `start_dirop()`, `end_dirop()`, `start_creating()`, `start_removing()`, and rename bracketing helpers.
- Mutation APIs include `vfs_create()`, `vfs_mknod()`, `vfs_mkdir()`, `vfs_rmdir()`, `vfs_unlink()`, `vfs_symlink()`, `vfs_link()`, `vfs_rename()`, and syscall-facing filename wrappers.
- Open APIs include `do_file_open()`, `do_file_open_root()`, `path_openat()`, `vfs_tmpfile()`, and `kernel_tmpfile_open()`.
- Symlink helpers include `vfs_readlink()`, `vfs_get_link()`, `page_get_link()`, `page_readlink()`, and `page_symlink()`.

## Control Flow

Pathname handling starts by copying a user or kernel string into `struct filename`, using embedded storage for short names and separate allocation for long names. Lookup initializes `struct nameidata` with `set_nameidata()`, usually attempts `path_lookupat()` or `path_parentat()` in RCU mode first, falls back to ref-walk on `-ECHILD`, and retries with revalidation on `-ESTALE`.

Path walking begins in `path_init()`, which chooses root, current working directory, supplied root, or dirfd start point and samples mount and rename sequence counters. `link_path_walk()` repeatedly checks search permission, hashes the next component, handles `.` and `..`, performs fast dcache lookup via `lookup_fast()`, falls back to `lookup_slow()`, crosses mounts via `handle_mounts()`, and follows symlinks through `pick_link()` while enforcing symlink depth and hardening rules. `complete_walk()` exits RCU mode if needed and performs final scoped-lookup and weak-revalidation checks.

Open follows a related flow but gives special treatment to the final component. `open_last_lookups()` handles trailing slashes, creation intent, atomic open, directory locking, write-mount acquisition, and delegation retries. `do_open()` enforces create/exclusive semantics, sticky-directory creation hardening, directory constraints, `O_TRUNC`, `O_NOATIME`, LSM post-open hooks, and final `vfs_open()`.

Mutation wrappers first resolve parent paths and lock directories. VFS-level operations then enforce idmap-aware permissions, immutable/append-only restrictions, link-count and mountpoint rules, device-cgroup checks, LSM hooks, delegation breaking, fsnotify events, and finally call the filesystem's inode operation such as `create`, `mkdir`, `unlink`, `symlink`, `link`, or `rename`.

## Dependencies

The file depends on a large VFS surface: dentries, inodes, mounts, user namespaces, idmapped mounts, credentials, ACLs, LSM hooks, audit, fsnotify, device cgroups, file allocation, write access accounting, and syscall definitions. It includes private VFS headers `internal.h` and `mount.h` and calls mount helpers such as `__lookup_mnt()`, `lookup_mnt()`, `finish_automount()`, and `__legitimize_mnt()`.

## Integration Points

- Filesystems, including Minix, are invoked through inode operation tables populated in their inode setup code.
- Mount idmapping from `mnt_idmapping.c` is consumed throughout permission, creation, ownership, and sticky-bit checks.
- `mount.h` structures and helpers are used for mount crossing, `follow_up()`, `follow_down()`, local mountpoint checks, and detach handling during removal.
- Pagecache symlink helpers are used by filesystems that store symlink bodies in file data, including Minix.
- Syscalls `mknod`, `mkdir`, `unlink`, `rmdir`, `symlink`, `link`, and `rename` enter this file through syscall wrappers.

## Risks

- RCU-walk to ref-walk transitions are subtle; sequence validation, reference acquisition, and `terminate_walk()` cleanup must remain paired.
- Path-scoping flags such as `LOOKUP_BENEATH`, `LOOKUP_IN_ROOT`, `LOOKUP_NO_XDEV`, `LOOKUP_NO_SYMLINKS`, and `LOOKUP_NO_MAGICLINKS` are security boundaries.
- Idmapped mount handling affects ownership checks, ACL checks, writeback safety for unmapped ids, and capability checks.
- Rename locking is intentionally complex to avoid directory loops and deadlocks; changes must preserve parent/child lock ordering and `s_vfs_rename_mutex` rules.
- Error-code ordering is user-visible, especially for creation on read-only mounts, trailing slashes, sticky directories, and delegation retries.
- Symlink following must preserve `MAXSYMLINKS`, delayed-call cleanup, atime updates, and LSM/audit behavior.

## Test and Build Signals

- Build coverage includes syscall wrappers, VFS exports, idmap-aware operation signatures, LSM hooks, ACL configuration, fsnotify, and mount internals.
- Path-walk tests should cover absolute and relative paths, dirfd paths, empty path flags, trailing slashes, `.` and `..`, symlink chains, magic links, mount crossings, automounts, scoped lookups, and RCU fallback.
- Permission tests should cover POSIX ACLs, capabilities, read-only mounts, immutable/append-only files, unmapped ids, idmapped mounts, device nodes, sticky directories, and protected symlink/hardlink sysctls.
- Mutation tests should cover create, open with `O_CREAT`/`O_EXCL`/`O_TRUNC`, tmpfile, mknod, mkdir, unlink, rmdir, symlink, hardlink, rename variants, delegation retry, mountpoint busy cases, and fsnotify/audit side effects.
