# Research: sources/linux/drivers/android/binderfs.c

## Purpose
This file implements BinderFS, the dedicated filesystem used to create and manage Binder device nodes dynamically per mount and IPC namespace. It handles mount options, superblock setup, binder-control ioctl device creation, dynamic Binder device allocation, feature exposure, and optional log-file population.

## Important APIs/Data Structures
- Mount and feature state: `binderfs_info`, `binderfs_mount_opts`, local `binder_features`.
- Core operations: `binderfs_binder_device_create`, `binder_ctl_ioctl`, `binderfs_evict_inode`, `binderfs_fill_super`, `binderfs_kill_super`, `init_binderfs`.
- Mount context plumbing: `binderfs_fs_context_parse_param`, `binderfs_fs_context_reconfigure`, `binderfs_init_fs_context`, `binderfs_fs_context_get_tree`.
- File/dentry helpers: `binderfs_binder_ctl_create`, `binderfs_create_file`, `binderfs_create_dir`, `binderfs_rename`, `binderfs_unlink`.
- Filesystem registration object: `binder_fs_type`.

## Control Flow
Initialization starts in `init_binderfs()`, which validates default device names, allocates a character-device major, and registers the `binder` filesystem type. On mount, `binderfs_init_fs_context()` seeds default mount options, `binderfs_fill_super()` allocates `binderfs_info`, configures the superblock, creates the root inode, creates the `binder-control` device, auto-creates any devices listed in `binder_devices_param`, populates the `features/` directory, and optionally creates `binder_logs/` when `stats=global`.

Dynamic device creation is driven by `binder_ctl_ioctl()` on `binder-control`, which handles `BINDER_CTL_ADD` by copying in a `binderfs_device` request and forwarding it to `binderfs_binder_device_create()`. That helper reserves a global minor number, allocates a `binder_device`, instantiates a character-device inode bound to `binder_fops`, creates a persistent dentry, copies the major/minor back to userspace if requested, and registers the device with Binder core. Teardown runs through inode eviction and `binderfs_kill_super()`, which free minors, unregister devices once refcounts hit zero, drop IPC namespace references, and free mount-private state.

## Dependencies
- Linux VFS, fs_context, inode/dentry, IDA, namespace, and character-device infrastructure.
- Binder internal declarations from `binder_internal.h`.
- Binder UAPI headers for binder and binderfs ioctls/types.

## Integration Points
- Exposes dynamic Binder devices backed by `binder_fops` from the core driver.
- Calls `binder_add_device()`/`binder_remove_device()` to synchronize with the Binder device registry.
- Surfaces Binder feature booleans and debug/log entries defined elsewhere in the Binder driver.
- Honors IPC namespace ownership and user-namespace root uid/gid mapping for created device nodes.

## Risks
- Minor number allocation is global while devices are per-mount, so cleanup correctness is important to avoid leaks or exhaustion.
- Mount-option handling has privilege-sensitive behavior (`stats=global` requires `CAP_SYS_ADMIN`).
- The filesystem deliberately clears `SB_I_NODEV`; the safety argument relies on device creation remaining tightly gated through `binder-control`.

## Test/Build Signals
- Successful build requires `CONFIG_ANDROID_BINDERFS` integration with Binder core.
- Feature and log directories provide runtime signals that the filesystem mounted and initialized correctly.
- No dedicated BinderFS tests are listed here, so validation is mainly through mount/device-creation behavior.
