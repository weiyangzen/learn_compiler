# Research: sources/linux/fs/smb/client/cifs_ioctl.h

## Purpose
This header defines userspace ioctl payload structures and command numbers for CIFS/SMB3-specific operations, including mount information, tcon identity, snapshots, passthrough query/set/fsctl, key dumps for debugging, change notifications, server-side copy, integrity, and shutdown.

## Important APIs/Data Structures
- `struct smb_mnt_fs_info` reports mount/share/filesystem capabilities and attributes.
- `struct smb_mnt_tcon_info` returns tree id and session id.
- `struct smb_snapshot_array` describes snapshot enumeration output.
- `struct smb_query_info` is a flexible-buffer request for passthrough query, fsctl, or set-info operations.
- `struct smb3_key_debug_info` and `struct smb3_full_key_debug_info` carry encryption/session key debug data.
- `struct smb3_notify` and `struct smb3_notify_info` describe SMB change notification requests and returned data.
- `CIFS_IOC_*` macros assign ioctl numbers under magic `0xCF`, plus `CIFS_IOC_SHUTDOWN`.

## Control Flow
This header has no executable flow. Ioctl handlers elsewhere copy these packed structures from/to userspace, inspect flags and lengths, and dispatch corresponding SMB requests or local state operations.

## Dependencies
The definitions depend on UAPI ioctl encoding macros, fixed-width kernel integer types, and protocol constants such as key lengths and SMB3 signing/encryption key sizes supplied by included CIFS headers in users.

## Integration Points
The ioctl command numbers are part of the CIFS userspace ABI. CIFS VFS ioctl code consumes these structures to implement features like snapshot enumeration, passthrough info queries, full key dumping, and shutdown. Debug key ioctls are controlled by build and runtime security expectations.

## Risks
These packed layouts are ABI-sensitive; field reordering or size changes would break userspace. Flexible data arrays rely on correct length validation to avoid overreads or overwrites. Key-dump structures are security-sensitive and should only be reachable under explicit debug support. `_IOR/_IOWR` direction and payload type must match handler behavior.

## Test/Build Signals
Build signals include successful ioctl handler compilation against these structs. Runtime coverage should include ABI size checks, invalid buffer lengths, passthrough query/fsctl/set paths, snapshot enumeration, notify requests, tcon/mount info, shutdown flags, and debug key access policy.
