# Research: sources/linux/fs/bpf_fs_kfuncs.c

## Purpose
This file exposes filesystem-related kfuncs to BPF LSM programs. It provides safe wrappers for task executable file references, path rendering, xattr reads/writes/removals, cgroup xattr reads, and BTF registration/filtering that limits the APIs to the intended BPF program type.

## Important APIs/Data Structures
- Kfuncs include `bpf_get_task_exe_file()`, `bpf_put_file()`, `bpf_path_d_path()`, `bpf_get_dentry_xattr()`, `bpf_get_file_xattr()`, `bpf_set_dentry_xattr()`, `bpf_remove_dentry_xattr()`, and optionally `bpf_cgroup_read_xattr()`.
- Locked internal variants `bpf_set_dentry_xattr_locked()` and `bpf_remove_dentry_xattr_locked()` are exported for hook contexts that already hold `d_inode`.
- `bpf_fs_kfunc_set_ids` lists public kfunc IDs and verifier flags such as `KF_ACQUIRE`, `KF_RELEASE`, `KF_RET_NULL`, and `KF_SLEEPABLE`.
- `d_inode_locked_hooks` is a BTF set identifying BPF LSM hooks where the inode is already locked.

## Control Flow
Reference kfuncs simply wrap `get_task_exe_file()` and `fput()` with verifier-enforced acquire/release pairing. `bpf_path_d_path()` calls `d_path()`, then normalizes the returned tail pointer into the caller buffer with `memmove()`.

Xattr reads validate dynptr access, enforce allowed prefixes (`user.` and `security.bpf.` for dentry/file reads), check inode read permission, and call `__vfs_getxattr()`. Writes/removals only allow `security.bpf.` names, check write permission, and call low-level VFS xattr helpers. The unlocked public write/remove kfuncs take `inode_lock()` around the locked helpers. Cgroup xattr reads are limited to `user.` and use `kernfs_xattr_get()`.

Registration occurs at `late_initcall()` through `register_btf_kfunc_id_set()`. The filter allows the registered IDs only for `BPF_PROG_TYPE_LSM`.

## Dependencies
The file depends on BPF/BTF kfunc infrastructure, BPF LSM attach metadata, dynptr internals, VFS path and xattr helpers, inode permissions, fsnotify, kernfs, cgroups, and xattr namespace constants.

## Integration Points
The verifier consumes BTF ID flags to enforce reference lifetime and sleepable-context constraints. BPF LSM hook code can query `bpf_lsm_has_d_inode_locked()` to select locked versus locking xattr helpers. Filesystem notifications are emitted after successful BPF-driven xattr mutations, but post-security hooks are intentionally skipped to avoid recursive/deadlock-prone LSM callbacks.

## Risks
- Prefix checks are security boundaries; broadening allowed xattr namespaces would expose sensitive metadata.
- Locked and unlocked variants must be called from the right hook context to avoid double-locking or unlocked mutation.
- Dynptr size/data validation must happen before VFS access.
- `bpf_path_d_path()` returns positive length including NUL; callers must handle truncation/errors by return code.
- Skipping post-security hooks is deliberate but changes observability compared with normal VFS xattr paths.

## Test/Build Signals
Build signals include BPF, BTF, BPF LSM, optional cgroup, and optional security-path configurations. Runtime/selftest signals include verifier enforcement of acquire/release pairing, rejection from non-LSM program types, allowed and denied xattr namespace reads/writes, locked-hook detection, and sleepable-only kfunc availability.
