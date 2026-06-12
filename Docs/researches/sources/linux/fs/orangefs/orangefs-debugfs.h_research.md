# Research: sources/linux/fs/orangefs/orangefs-debugfs.h

## Purpose
This header declares the OrangeFS debugfs interface used by module initialization and device ioctls. It keeps debugfs implementation details out of callers.

## Important APIs and Data Structures
Declared functions are `orangefs_debugfs_init()`, `orangefs_debugfs_cleanup()`, `orangefs_prepare_debugfs_help_string()`, `orangefs_debugfs_new_client_mask()`, `orangefs_debugfs_new_client_string()`, and `orangefs_debugfs_new_debug()`. The ioctl-facing functions accept `void __user *` pointers to userspace-provided debug structures.

## Control Flow
The header has no executable flow. It defines the lifecycle and update sequence expected by callers: prepare help text, initialize debugfs, accept client mask/string/debug updates while the daemon runs, and clean up on module exit.

## Dependencies
The prototypes depend on kernel `__user` annotations and are implemented in `orangefs-debugfs.c`. Callers also require the protocol structures that those `void __user *` arguments point to.

## Integration Points
`orangefs-mod.c` uses initialization, help-string preparation, and cleanup. `devorangefs-req.c` dispatches `ORANGEFS_DEV_CLIENT_MASK`, `ORANGEFS_DEV_CLIENT_STRING`, and `ORANGEFS_DEV_DEBUG` ioctls to the update functions.

## Risks
The pointer-typed ioctl APIs are intentionally opaque in the header, so type safety is enforced only inside `orangefs-debugfs.c`. Callers must pass the correct user buffer for each command.

## Test and Build Signals
Build signals are successful prototype resolution in module and device-request objects. Runtime signals are debugfs directory creation, ioctl-driven client debug metadata updates, and clean debugfs teardown.
