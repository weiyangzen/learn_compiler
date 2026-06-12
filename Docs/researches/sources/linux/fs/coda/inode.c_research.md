# Research: sources/linux/fs/coda/inode.c

## Purpose
This file provides Coda superblock and mount-context handling, Coda inode cache allocation, and VFS inode operations for attribute get/set. It is the bridge between the Coda filesystem type and the per-device `venus_comm` channel opened through the Coda pseudo device.

## Important APIs/Data Structures
- `struct coda_fs_context` stores the selected Coda pseudo-device minor index parsed from `fd=`.
- `coda_inode_cachep` backs `struct coda_inode_info` allocation through `coda_alloc_inode()` and `coda_free_inode()`.
- `coda_super_operations` wires Coda inode allocation, eviction, `put_super`, and `statfs` into VFS.
- `coda_fs_type` registers the `"coda"` filesystem and declares binary mount-data compatibility.

## Control Flow
Mount parsing accepts modern `fd` fs-parameter input or legacy `struct coda_mount_data`. `coda_set_idx()` validates that the supplied file is a Coda psdev character device and records its minor. `coda_get_tree()` rejects non-initial PID namespaces, then `get_tree_nodev()` calls `coda_fill_super()`.

`coda_fill_super()` locks the selected `venus_comm`, verifies that Venus has the device open and that it is not already mounted, attaches the superblock, initializes anonymous-superblock fields, obtains the root FID via `venus_rootfid()`, creates the root Coda inode with `coda_cnode_make()`, and installs the root dentry. On failure it detaches the superblock from `venus_comm`.

Attribute operations revalidate or send a Venus setattr upcall, then refresh local inode attributes and clear cached permissions.

## Dependencies
The file depends on Coda protocol definitions from `<linux/coda.h>`, pseudo-device state from `coda_psdev.h`, local inode/cache helpers from `coda_linux.h` and `coda_cache.h`, and Venus upcall APIs implemented in `upcall.c`.

## Integration Points
It is initialized by `psdev.c` via `coda_init_inodecache()` and `register_filesystem(&coda_fs_type)`. It binds each mounted filesystem instance to one `coda_comms[]` entry and exposes file inode operations used by regular Coda inodes.

## Risks
The `venus_comm` and superblock lifetime are tightly coupled; stale `vc_sb` state would block future mounts or misroute upcalls. Namespace restrictions are intentional and should not be relaxed without auditing Venus/user-namespace assumptions. `coda_put_super()` destroys `vc_mutex`, while psdev setup initializes it, so teardown ordering matters.

## Test/Build Signals
Build coverage comes from enabling the Coda module/filesystem. Runtime signals include successful `/dev/cfsN` open by Venus, successful `mount -t coda -o fd=<fd>`, root FID logging, correct `statfs`, and clean unmount/remount on the same psdev minor.
