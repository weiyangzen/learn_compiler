# Research: sources/linux/fs/fuse/control.c

## Purpose
`control.c` implements the `fusectl` control filesystem. It exposes per-connection control files for inspecting waiting request counts, aborting a connection, and tuning background request limits.

## Important APIs and Data Structures
The file defines the `fusectl` `file_system_type`, context operations, and file operations for `waiting`, `abort`, `max_background`, and `congestion_threshold`. `fuse_control_sb` tracks the singleton control superblock. Connection directory entries store a borrowed `struct fuse_conn` pointer in `inode->i_private`.

## Control Flow
Mounting `fusectl` calls `fuse_ctl_fill_super()`, fills a simple superblock, records it under `fuse_mutex`, and creates entries for existing connections. `fuse_ctl_add_conn()` creates a directory named by connection device id and adds control files. Reads snapshot connection state after taking a connection reference. Writes validate input, apply capability-limited bounds, and update connection fields under the appropriate lock. Writing `abort` calls `fuse_abort_conn()`. Unmount clears `fuse_control_sb` and kills the anonymous superblock.

## Dependencies
The file depends on simplefs helpers, FUSE global connection lists and locks, fs_context mounting, inode/dentry creation APIs, and capability checks for limit writes.

## Integration Points
FUSE connection setup and teardown call `fuse_ctl_add_conn()` and `fuse_ctl_remove_conn()` while holding `fuse_mutex`. The control files manipulate fields consumed by request scheduling in `dev.c`, especially background blocking and congestion thresholds.

## Risks
The control filesystem relies on `fuse_mutex` to keep `i_private` connection pointers valid while acquiring references. Limit writes by unprivileged users are capped by global tunables. Removing a connection must clear `i_private` to prevent later operations on stale connections.

## Test/Build Signals
Signals include mounting and unmounting `fusectl`, observing per-connection directories, reading `waiting`, writing valid and invalid limits, unprivileged bound enforcement, and abort behavior on active FUSE mounts.
