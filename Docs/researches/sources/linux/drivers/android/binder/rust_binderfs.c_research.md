# Research: sources/linux/drivers/android/binder/rust_binderfs.c

## Purpose
This file implements the C binderfs filesystem support used by the Rust Binder driver. It mounts the `binder` filesystem, creates binder device nodes and the control device, exposes feature and log files, and bridges device creation/opening to Rust-owned Binder contexts and file operations.

## Important APIs/Data Structures
- Global binderfs state: `binderfs_dev`, `binderfs_minors_mutex`, `binderfs_minors`.
- `binder_features`: current feature flags exposed under `features/`.
- Device creation path: `binderfs_binder_device_create`, `binder_ctl_ioctl`, `binderfs_binder_ctl_create`.
- Filesystem lifecycle: `binderfs_fill_super`, `binderfs_init_fs_context`, `binderfs_fs_context_parse_param`, `binderfs_fs_context_reconfigure`, `binderfs_kill_super`, `init_rust_binderfs`.
- Debug/log helpers: `init_binder_features`, `init_binder_logs`, `rust_binderfs_create_proc_file`, `rust_binderfs_remove_file`.
- Operations tables: `binderfs_super_ops`, `binder_ctl_fops`, `binderfs_dir_inode_operations`, `binder_fs_type`.

## Control Flow
At module init, `init_rust_binderfs` validates default device names, allocates a character-device major, and registers the `binder` filesystem type. On mount, `binderfs_fill_super` sets superblock flags, allocates `binderfs_info`, creates the root dentry, creates `binder-control`, instantiates default binder device nodes from `CONFIG_ANDROID_BINDER_DEVICES`, creates `features/`, and conditionally creates `binder_logs/` if `stats=global` was requested.

Binder device creation is centralized in `binderfs_binder_device_create`. It reserves a minor number, allocates a `binder_device`, creates a Rust Binder context via `rust_binder_new_context`, allocates an inode, copies device info back to userspace if needed, and creates the persistent dentry. The control device exposes this through `BINDER_CTL_ADD`.

Normal Rust-backed binder devices use `rust_binder_fops`; binder-control uses `binder_ctl_fops`. When inodes are evicted, `binderfs_evict_inode` returns the minor number, drops the Rust context, and frees the inode-private `binder_device`.

The binder logs path creates `stats`, `state`, `transactions`, and `proc/` files. `rust_binderfs_create_proc_file` is called from Rust when a process opens a binder device, adding a per-pid log file if one does not already exist.

## Dependencies
- Depends on exports declared in `rust_binder_internal.h` and `rust_binder.h`, especially `rust_binder_fops`, `rust_binder_new_context`, `rust_binder_remove_context`, and the Rust show callbacks.
- Uses binderfs mount metadata types from `rust_binder_internal.h`.
- Consumes Binder UAPI definitions for binderfs ioctls and device naming rules.

## Integration Points
- This is the only filesystem/mount/device plumbing layer for the Rust Binder driver.
- Owns inode-private `binder_device` objects that carry Rust context references into opens.
- Exposes both static feature files and dynamic debug/state/stat views backed by Rust logic.

## Risks
- Minor-number accounting spans global IDA state plus per-mount `device_count`; mismatches would leak device slots or overcommit minors.
- The control-device and normal-device teardown paths rely on `binder_device.ctx` nullability semantics remaining consistent.
- Mount option reconfiguration forbids stats-mode changes after mount; callers relying on dynamic toggling will fail.
- Per-process proc log creation tolerates `EEXIST`, so visibility depends on races between concurrent opens and removals being benign.

## Test/Build Signals
- Build signals include successful registration of the `binder` filesystem and character-device major.
- Runtime validation includes mounting binderfs, creating devices through `binder-control`, opening Rust-backed binder devices, reading `features/*`, and reading `binder_logs/*` plus per-pid proc entries when `stats=global` is enabled.
