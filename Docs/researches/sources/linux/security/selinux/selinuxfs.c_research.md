# Research: sources/linux/security/selinux/selinuxfs.c

## Purpose

This file implements `selinuxfs`, the pseudo-filesystem that exposes SELinux policy and runtime control APIs to userspace. It supports policy load/read, enforcement status, kernel status mmap, context and access computations, booleans, AVC/security-server stats, initial contexts, class/permission discovery, policy capabilities, and a labeled `/sys/fs/selinux/null` character device.

## Important APIs/Data Structures

- `enum sel_inos` assigns stable inode indices for top-level selinuxfs nodes.
- `struct selinux_fs_info` tracks dynamic boolean/class directories, pending boolean values, inode allocation, and the superblock.
- File operation groups include `sel_enforce_ops`, `sel_load_ops`, `sel_policy_ops`, `transaction_ops`, boolean ops, AVC stats ops, status ops, and class/permission/policycap ops.
- `struct policy_load_memory` stores a vmalloc-backed policy snapshot for read and mmap.
- `init_sel_fs()` registers and mounts selinuxfs and populates `selinux_null`.

## Control Flow

Mount setup enters through `init_sel_fs()`, `register_filesystem()`, `kern_mount()`, and `sel_fill_super()`. `sel_fill_super()` creates static top-level files, dynamic directories, AVC/SS files, initial context files, class directories, and policy capability files. Policy writes to `load` are permission-checked, copied from userspace, parsed by `security_load_policy()`, materialized into temporary boolean/class trees, atomically swapped into the filesystem, and committed with `selinux_policy_commit()`.

Transaction files use `simple_transaction_get()` and dispatch by inode number to compute access, create, relabel, member, or context validation responses. Boolean files expose current and pending values; `commit_pending_bools` applies pending values through `security_set_bools()`. Status and policy files support read-only mmap-style access with explicit write protections.

## Dependencies

The file depends on VFS/simplefs helpers, fs context APIs, vmalloc, usercopy, audit, kobject mount points, SELinux AVC/security-server functions, conditional boolean APIs, IMA measurement, and inode security structures from `objsec.h`.

## Integration Points

Userspace policy tools interact with this file through `/sys/fs/selinux`. AVC and security-server internals feed stats and decisions into exported files. Policy reload updates netlink/status/IMA indirectly through security-server commit logic and direct enforcement-write notifications. The dynamic class/permission tree is populated from the currently loaded policy.

## Risks

Policy-load failure paths must cancel uncommitted load state and remove temporary dentries. Dynamic boolean/class directory swapover relies on VFS rename locking and temporary `.swapover` dentries with denied permissions. Many write paths parse whitespace-separated contexts with bounded buffers; oversized transaction responses return `-ERANGE`. Deprecated `disable`, `checkreqprot`, and `user` writes intentionally preserve compatibility while logging warnings or fixed responses.

## Test/Build Signals

Runtime signals include successful mount at the sysfs SELinux mount point, readable `policyvers`, `mls`, `status`, `policy`, and initial contexts, correct access/create/relabel/member transaction responses, boolean update/commit behavior, policy reload with regenerated class/boolean files, and AVC/security-server stats reads. Build signals include configurations with and without AVC stats and development enforcement writes.
