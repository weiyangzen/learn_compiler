# Research: sources/linux/fs/smb/client/ioctl.c

## Purpose
This file implements CIFS/SMB VFS ioctl handling. It receives user ioctl commands on CIFS files, validates the file/session context, copies structured data to or from userspace, and dispatches protocol-specific work to SMB server operation hooks.

## Important APIs and Data Structures
- `cifs_ioctl()` is the exported dispatch function for `unlocked_ioctl`.
- `cifs_ioctl_query_info()` builds a UTF-16 path and calls `server->ops->ioctl_query_info`.
- `cifs_ioctl_copychunk()` implements server-side copy by validating a source file descriptor and calling `cifs_file_copychunk_range()`.
- `smb_mnt_get_tcon_info()` and `smb_mnt_get_fsinfo()` fill user-visible mount/session information structures.
- `cifs_shutdown()` implements `CIFS_IOC_SHUTDOWN`, setting `CIFS_MOUNT_SHUTDOWN` after admin capability checks.
- `cifs_dump_full_key()` and the `CIFS_DUMP_KEY` path expose SMB3 encryption/session keys to `CAP_SYS_ADMIN` callers for debugging.

## Control Flow
`cifs_ioctl()` obtains an XID, traces the command with the file's persistent FID when available, then switches on the ioctl number. Flag ioctls either read legacy Unix extended attributes or synthesize compressed-file state from cached inode attributes. Copychunk validates write access on the target, obtains a write reference to the mount, validates that the source fd is also a CIFS file, rejects directories, and copies the source size to the target through the SMB copychunk path.

Mount info ioctls either use the open file's tlink or acquire a superblock tlink. Snapshot, notify, query-info, set-integrity, compression, and encryption-key commands are delegated to server ops when supported. Shutdown and key-dump ioctls have explicit privilege checks. All paths release acquired tlinks and call `free_xid()` before returning.

## Dependencies
The file depends on Linux VFS file, fd, mount write, usercopy, capability, and ioctl conventions. It depends on CIFS internal structures (`cifsFileInfo`, `cifs_tcon`, `cifs_sb_info`, `cifs_ses`) and protocol hooks in `smb2proto.h`/`smb2glob.h`. UAPI structures and command numbers come from `cifs_ioctl.h`; shutdown flag meanings follow XFS-style going-down ioctls.

## Integration Points
`cifs_ioctl()` is installed in CIFS file operation tables selected elsewhere, especially `inode.c`. It integrates with SMB2/SMB3 operations for compression, integrity, query info, notify, snapshots, and encryption. The copychunk ioctl bridges local fd validation with remote server-side copy, while the mount-info ioctls expose kernel mount/session state to userspace tools.

## Risks
- Usercopy size and pointer handling is security-sensitive, especially for key-dump and variable-size full-key buffers.
- `CIFS_DUMP_KEY` and `CIFS_DUMP_FULL_KEY` intentionally expose sensitive keys; capability checks and encryption-required checks must remain intact.
- Some commands require `filep->private_data`; unopened path-like contexts return the default `-ENOTTY` or break out silently.
- Full-key session lookup walks global session lists under locks and must hold a session reference when used outside the critical section.
- Copychunk assumes the source file's ioctl handler equals `cifs_ioctl` as a filesystem-type check; changes to file operation wiring could affect this validation.

## Test and Build Signals
- Build should cover ioctl UAPI structures, SMB2/SMB3 encryption key sizes, and optional legacy POSIX branches.
- Runtime checks should exercise `FS_IOC_GETFLAGS`, compression setting, copychunk between two CIFS files, copychunk rejection for non-CIFS fds/directories, mount info ioctls, notify ioctls on directories, unsupported commands, shutdown permission failure, and key-dump permission failure/success on encrypted mounts.
