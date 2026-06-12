# Research: sources/linux/fs/autofs/dev-ioctl.c

## Purpose
This file implements the autofs miscellaneous-device ioctl control interface. It lets userspace automount daemons manage autofs mounts even when the mountpoint is covered by another mount, supporting mount-fd reopening, protocol queries, wait release/failure, daemon pipe reconnection, catatonic mode, expiration, requester lookup, umount checks, and mountpoint detection.

## Important APIs/Data Structures
- `autofs_dev_ioctl_init()` and `autofs_dev_ioctl_exit()` register/deregister the misc device.
- `_autofs_dev_ioctl()` is the common dispatcher for native and compat ioctl entry points.
- `struct autofs_dev_ioctl` is copied from userspace, validated, passed to command handlers, and copied back.
- `ioctl_fn` handlers implement version, protover, protosubver, openmount, closemount, ready, fail, setpipefd, catatonic, timeout, requester, expire, askumount, and ismountpoint commands.
- `lookup_dev_ioctl()` maps command numbers to handler functions with nospec-safe indexing.

## Control Flow
The dispatcher verifies the ioctl type/range, enforces `CAP_SYS_ADMIN` for all commands except interface version and mountpoint checks, copies the variable-sized parameter block from userspace, validates version and optional path data, resolves the handler, and conditionally resolves `param->ioctlfd` to an autofs file. For most commands the file must belong to `autofs_fs_type`, and non-daemon callers are rejected unless making the mount catatonic.

`openmount` finds the topmost autofs mount matching a path and encoded device number, then returns a readonly close-on-exec fd. `closemount` closes a prior fd. `ready` and `fail` release waitqueue tokens through `autofs_wait_release()`. `setpipefd` only works while catatonic, validates PID namespace consistency, validates/prepares the new pipe fd, swaps daemon process group/pipe state, records mount namespace id, and clears catatonic state. `catatonic` closes communication through `autofs_catatonic_mode()`.

`timeout` either updates the superblock expiration timeout or, for indirect mounts with a trailing path component, updates per-dentry expiration override state. `requester` finds the matching mount and reports the uid/gid that triggered the last request. `expire` asks expiration code to expire one candidate. `askumount` reports `may_umount()`. `ismountpoint` has fd-relative and path-only modes and returns mountpoint status plus device and covering filesystem magic.

## Dependencies
The file depends on the autofs internal header, miscdevice registration, fd lookup/installation/close helpers, path lookup and mount traversal, capability checks, nospec array indexing, compat ioctl support, mount namespace identity, autofs wait/expire/catatonic helpers, and UAPI command structures/constants.

## Integration Points
`Makefile` links this object into `autofs4.o`, and autofs init/exit code calls the exported init/exit functions. Userspace automount daemons interact with `/dev/autofs` through this interface to reconnect to busy mounts and control ongoing automount operations. The dispatcher validates file descriptors against `autofs_fs_type`, tying the misc device to actual autofs superblocks.

## Risks
The variable-sized user parameter includes an optional path; size and NUL validation are critical. `check_name()` intentionally enforces different path rules for timeout commands than for other path commands. `setpipefd` changes daemon ownership and pipe state and is restricted to catatonic mounts to avoid hijacking live mounts. Mount traversal must correctly handle covered mountpoints and topmost autofs matching. The range check uses command-number arithmetic; off-by-one errors could admit invalid commands or reject the last valid command.

## Test/Build Signals
Build signals include miscdevice and autofs UAPI compatibility. Runtime tests should cover version mismatch, path validation, permission denial for unprivileged commands, openmount on covered direct/offset mounts, closemount, ready/fail token release, catatonic and pipe reconnection, per-dentry timeout updates, requester uid/gid reporting, repeated expire until `-EAGAIN`, askumount, ismountpoint with and without an autofs fd, and compat ioctl forwarding.
