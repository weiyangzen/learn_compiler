# Research: sources/linux/samples/vfs/test-fsmount.c

## Purpose
`test-fsmount.c` is a userspace sample for the fd-based mount API. It constructs an AFS filesystem context, creates it, converts it to a detached mount fd, and moves it onto `/mnt`.

## Important APIs/data structures
It wraps raw syscalls for `fsopen`, `fsconfig`, `fsmount`, and `move_mount`. The `E()` and `E_fsconfig()` macros centralize fatal error handling, while `check_messages()` drains kernel context messages from the fsopen fd.

## Control flow
`main()` opens an AFS filesystem context, sets the `source` parameter, issues `FSCONFIG_CMD_CREATE`, calls `fsmount()` with `MOUNT_ATTR_RDONLY`, closes the context fd, and attaches the mount using `move_mount()` with `MOVE_MOUNT_F_EMPTY_PATH`.

## Dependencies
It depends on Linux mount UAPI headers, raw syscall numbers, AFS availability, network/root cell reachability, permission to mount, and `/mnt` existing as a target.

## Integration points
It demonstrates the newer fs context API as a userspace caller and relies on kernel fsopen diagnostics returned through the context fd.

## Risks
The sample is environment-sensitive: AFS may be unavailable, mounting generally requires privilege, and moving onto `/mnt` can affect the host namespace. Fallback syscall `-1` makes unsupported libc/kernel combinations fail cleanly but only at runtime.

## Test/build signals
Build via `samples/vfs/Makefile`. Runtime success means the AFS mount appears at `/mnt`; errors are printed from fsopen/fsconfig diagnostics and errno.
