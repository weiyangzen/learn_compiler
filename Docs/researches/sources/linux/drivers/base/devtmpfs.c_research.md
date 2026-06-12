# Research: sources/linux/drivers/base/devtmpfs.c

## Purpose
`devtmpfs.c` implements the kernel-managed `/dev` filesystem. It creates an internal tmpfs/ramfs instance early at boot, then services device-node creation and removal requests from the driver core through a dedicated kernel thread.

## Important APIs/Data Structures
The request queue uses `struct req` with node name, mode, ownership, target device, completion, and error fields. Exported entry points are `devtmpfs_create_node()`, `devtmpfs_delete_node()`, `devtmpfs_mount()`, and `devtmpfs_init()`. Internal filesystem plumbing is defined by `internal_fs_type`, `dev_fs_type`, and `devtmpfs_context_ops`.

## Control Flow
`devtmpfs_init()` mounts an internal `devtmpfs`, derives a reconfiguration-capable `fs_context_operations` table, registers the public filesystem type, and starts `kdevtmpfs`. The thread runs `devtmpfs_setup()` to isolate its mount namespace and then loops in `devtmpfs_work_loop()`. Driver-core requests enqueue `struct req` objects via `devtmpfs_submit_req()` and sleep until the thread calls either `handle_create()` or `handle_remove()`. Removal verifies that an inode was kernel-created and still matches the target `dev_t` before unlinking and pruning now-empty parent directories.

## Dependencies
The file depends on VFS path helpers, tmpfs/ramfs initialization, mount namespace setup, kernel threads, driver-core `device_get_devnode()`, and block/char-device metadata from `struct device`.

## Integration Points
Driver-core device registration paths call `devtmpfs_create_node()` and `devtmpfs_delete_node()` when a device has a `devt`. `driver_init()` invokes `devtmpfs_init()` early, and a later boot step can call `devtmpfs_mount()` to mount `/dev` automatically. Subsystems influence node names, permissions, uid, and gid through `device_get_devnode()`.

## Risks
All node mutations serialize through one worker thread, so hangs there stall `/dev` updates globally. Safety depends on `inode->i_private == &thread` and `dev_t` checks to avoid deleting user-managed nodes, but mismatched naming or ownership could still leave stale directories or nodes behind. The implementation also assumes the initial internal mount succeeds before public mounts occur.

## Test/Build Signals
Behavior varies with `CONFIG_DEVTMPFS_MOUNT`, `CONFIG_TMPFS`, and `CONFIG_DEVTMPFS_SAFE`. Kernel logs emit `initialized`, `mounted`, or explicit mount/configuration failures. Practical validation is device-node appearance/disappearance in `/dev`, correct permissions, and successful automount when requested.
