# Research: sources/linux/include/linux/nfs_common.h

## Purpose
Declares error-code mapping helpers shared by NFS client and server code.

## Important APIs/Data Structures
`nfs_stat_to_errno()` maps NFS status values to Linux errno. `nfs4_stat_to_errno()` maps NFSv4 status values. `nfs_localio_errno_to_nfs4_stat()` maps local Linux errors back to NFSv4 status for LOCALIO paths.

## Control Flow
Callers translate protocol status at RPC boundaries: server/client decode paths convert NFS status to local errors, while LOCALIO maps local failures back to protocol status.

## Dependencies
Includes errno definitions and UAPI NFS status values.

## Integration Points
Used by NFS client, NFS server, and private local I/O code where protocol and local error domains meet.

## Risks
Incorrect mappings can change userspace-visible errors or protocol replies. LOCALIO reverse mapping must not leak inappropriate local errno values.

## Test/Build Signals
Build both client/server NFS paths. Tests should verify common NFSv2/v3/v4 error conversions and localio error propagation.
