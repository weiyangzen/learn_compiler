# Research: sources/linux/fs/autofs/autofs_i.h

## Purpose
This internal header defines shared autofs filesystem state, flags, helper routines, and cross-file prototypes. It is the coordination point for autofs dentries/inodes, superblock-private state, wait queues, daemon pipe setup, expiration lists, and VFS automount flags.

## Important APIs/Data Structures
- `struct autofs_info` stores per-dentry/inode state: dentry reference, flags, expire completion, active/expiring list nodes, superblock info, timeout data, use count, requester uid/gid, and RCU head.
- `struct autofs_wait_queue` represents pending daemon requests with a waitqueue, token, target name/device/inode, requester credentials/pids, status, and wait count.
- `struct autofs_sb_info` stores filesystem-wide autofs state: protocol version, pipe file, daemon process group, mount namespace id, flags, timeout, type, locks, wait queues, active/expiring lists, and superblock pointer.
- Helper macros/flags include `AUTOFS_INF_EXPIRING`, `AUTOFS_INF_WANT_EXPIRE`, `AUTOFS_INF_PENDING`, `AUTOFS_INF_EXPIRE_SET`, `AUTOFS_SBI_CATATONIC`, `AUTOFS_SBI_STRICTEXPIRE`, and `AUTOFS_SBI_IGNORE`.
- Inline helpers cover `autofs_sbi()`, `autofs_dentry_ino()`, `autofs_oz_mode()`, pipe validation/preparation, device/inode encoding, managed dentry flag changes, and expiring-list maintenance.

## Control Flow
The header itself only contains inline helpers. `autofs_oz_mode()` grants raw filesystem access to the controlling daemon process group or catatonic mounts. Pipe helpers verify that the daemon communication fd is writable and FIFO-backed, then force packet-pipe behavior by setting `O_DIRECT` and clearing `O_NONBLOCK`. Managed-dentry helpers set or clear `DCACHE_NEED_AUTOMOUNT` and `DCACHE_MANAGE_TRANSIT` under the dentry lock. Expiring-list helpers add/remove dentry info nodes under `lookup_lock`.

## Dependencies
The header depends on autofs UAPI headers, VFS mount/namei/fs-context APIs, wait queues, completions, mutexes, spinlocks, RCU, user-copy types, mount namespace structures, and the internal mount header. It declares functions implemented by the autofs object files listed in the Makefile.

## Integration Points
All autofs implementation files include this header to share `autofs_sb_info` and `autofs_info` layout. `dev-ioctl.c` uses pipe helpers, `autofs_oz_mode()`, and device/inode helpers. Expiration and wait-queue code use the declared queue and expire APIs. Filesystem initialization exports `autofs_fs_type` and uses the parameter specs/init context declarations.

## Risks
The structures are shared across many autofs paths, so locking rules are implicit and important: `fs_lock`, `lookup_lock`, `wq_mutex`, and `pipe_mutex` protect different fields. `autofs_oz_mode()` is security-sensitive because it decides when the daemon bypasses automount behavior. Pipe flag mutation changes the referenced file's flags and assumes a FIFO. Dentry flag changes must be under `d_lock` to stay coherent with VFS path walk.

## Test/Build Signals
Build signals include all autofs objects agreeing on structure/prototype definitions. Runtime validation should cover daemon reconnect, catatonic mode, pending and expiring dentries, direct/indirect mount behavior, pipe validation failures, managed dentry flag transitions, and expiration-list add/remove under concurrent lookups.
