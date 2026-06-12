# Research: sources/linux/include/linux/nfs.h

## Purpose
Defines kernel NFS protocol constants and file-handle helpers, mainly for NFSv2/common client code plus Linux-private LOCALIO identifiers.

## Important APIs/Data Structures
`NFS_LOCALIO_PROGRAM`, `LOCALIOPROC_NULL`, and `LOCALIOPROC_UUID_IS_LOCAL` identify the private local I/O RPC program. `nfs_fh` stores a variable-size file handle up to `NFS_MAXFHSIZE`. Helpers include `nfs_compare_fh()`, `nfs_copy_fh()`, and `nfs_fhandle_hash()`. `nfs3_stable_how` describes write stability modes including an internal invalid value.

## Control Flow
NFS code copies, compares, and hashes file handles while managing inode identity and RPC arguments. Stable write mode values flow into write/commit paths.

## Dependencies
Depends on credentials, SUNRPC auth/message protocol, string helpers, crc32, and UAPI NFS constants.

## Integration Points
Included by NFS filesystem, XDR, mount, and localio headers as the common file-handle and protocol constant provider.

## Risks
`nfs_copy_fh()` trusts `source->size`; callers must ensure file handles were validated against `NFS_MAXFHSIZE`. Hashes are identifiers/diagnostics, not equality substitutes.

## Test/Build Signals
Build coverage comes from NFS client/server code. Tests should include file-handle comparison/copy with different sizes, hash stability, and stable-write mode propagation.
