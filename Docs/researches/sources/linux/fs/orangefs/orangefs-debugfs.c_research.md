# Research: sources/linux/fs/orangefs/orangefs-debugfs.c

## Purpose
This file implements OrangeFS debugfs controls under `/sys/kernel/debug/orangefs`. It exposes debug keyword help, kernel debug mask control, client debug mask control, and device-ioctl handlers that receive client debug metadata.

## Important APIs and Data Structures
Public functions include `orangefs_debugfs_init()`, `orangefs_debugfs_cleanup()`, `orangefs_prepare_debugfs_help_string()`, `orangefs_debugfs_new_client_mask()`, `orangefs_debugfs_new_client_string()`, and `orangefs_debugfs_new_debug()`. Important structures include `struct __keyword_mask_s` for kernel keyword mappings and `struct client_debug_mask` for userspace client keyword/mask pairs. Key file operations are `debug_help_fops` and `kernel_debug_fops`.

## Control Flow
Initialization converts the module debug mask to a sanitized keyword string, builds the debugfs directory, creates `debug-help`, and creates `kernel-debug`. The help file is a seq_file over one generated string. Reads of debug files return the stored keyword string. Writes to `kernel-debug` parse comma-separated keywords into `orangefs_gossip_debug_mask` and rewrite the displayed string. Writes to `client-debug` require a running daemon, parse client keywords into two mask values, send an `ORANGEFS_VFS_OP_PARAM` request to userspace, and update the displayed string. Device ioctl callbacks populate the client mask and keyword array, rebuild help text once client metadata is known, and update kernel/client masks provided by userspace.

## Dependencies
The file depends on debugfs, seq_file, user-copy helpers, OrangeFS operation allocation/service, daemon liveness checks, debug mask definitions, protocol structures for mask ioctls, and global `orangefs_gossip_debug_mask`.

## Integration Points
`orangefs-mod.c` calls `orangefs_prepare_debugfs_help_string(1)` and `orangefs_debugfs_init()` at module load, then `orangefs_debugfs_cleanup()` at unload. `devorangefs-req.c` dispatches debug-related ioctls into this file. Runtime logging across OrangeFS consumes the kernel debug mask set here, while the userspace daemon consumes client mask updates sent through `service_operation()`.

## Risks
Debug strings are fixed-size buffers; parsing and rebuilding must avoid overflow. Client keyword mappings are unknown until the daemon supplies them, so early help text is incomplete. `client-debug` writes depend on a live daemon and can fail if service_operation fails. The debugfs files are created with read-only mode bits in the table even though `.write` is present, so effective write availability depends on debugfs permissions and setup.

## Test and Build Signals
Build requires debugfs and OrangeFS protocol mask structures. Runtime tests should cover module debug-mask initialization, reading `debug-help`, client startup populating client keywords, setting kernel and client masks by keyword, invalid keyword sanitization, daemon-not-running failure for client updates, and cleanup removing the debugfs tree.
