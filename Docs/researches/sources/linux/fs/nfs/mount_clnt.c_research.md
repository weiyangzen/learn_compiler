# Research: sources/linux/fs/nfs/mount_clnt.c

## Purpose
`mount_clnt.c` implements the in-kernel client for the NFS MOUNT protocol. It obtains an initial NFS filehandle and optional authentication flavor list for NFSv2/v3 mounts by issuing MOUNTPROC MNT calls.

## Important APIs/Data Structures
- `nfs_mount()` is the public entry point declared in `internal.h`.
- `struct mountres` collects decoded mount status, resulting `nfs_fh`, and auth flavor output buffer.
- `mnt_errtbl` and `mnt3_errtbl` translate MOUNT v1/v3 protocol status values to Linux negative errno values.
- `mnt_procedures` and `mnt3_procedures` define RPC procinfo for MOUNT and UMOUNT.
- `mnt_program` registers program number `NFS_MNT_PROGRAM` with version 1 and 3 procedure tables.

## Control Flow
`nfs_mount()` validates the export path against `MNTPATHLEN`, initializes RPC timeout values, creates a transient RPC client for the MOUNT program, selects MOUNT v1 or v3 procedure by requested version, calls it synchronously, and shuts the client down. On success it leaves the decoded filehandle in `info->fh`; if no flavor list is returned, it fakes a permissive one-entry `RPC_AUTH_NULL` list so higher layers can continue flavor negotiation.

## Dependencies
The file depends on SunRPC client creation/call APIs, NFS mount constants, XDR stream helpers, NFS filehandle sizes, and timeout initialization from NFS core declarations.

## Integration Points
Mount parsing and server creation code supply `struct nfs_mount_request`. The decoded `nfs_fh` becomes the root filehandle used by version-specific NFS clients. The auth flavors feed mount security selection. `internal.h` exposes this file to the rest of the NFS client.

## Risks
XDR decode failures return `-EIO` or set `-EBADHANDLE` for invalid v3 filehandles. Unknown MOUNT status codes are mapped to `-EACCES`, which is conservative but lossy. Auth flavor decoding truncates to `NFS_MAX_SECFLAVORS` and caller-provided capacity. Path length checks use `strlen()`, so callers must provide a valid NUL-terminated path.

## Test/Build Signals
Build signals include MOUNT program procinfo compilation. Runtime signals include successful NFSv2/v3 mount negotiation, correct failure mapping for denied/missing exports, long export path rejection with `-ENAMETOOLONG`, v3 auth flavor population, and proper shutdown of the transient MOUNT RPC client.
