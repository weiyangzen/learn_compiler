# Research: sources/linux/fs/nfs/nfs42.h

## Purpose
`nfs42.h` declares NFSv4.2 procedure entry points and constants for advanced operations such as allocation, copy, clone, layout stats/error reporting, sparse/data seeking, and extended attributes.

## Important APIs/Data Structures
- `PNFS_LAYOUTSTATS_MAXDEV` limits layout stats devices per compound.
- `READ_PLUS_SCRATCH_SIZE` defines scratch space for READ_PLUS handling.
- Under `CONFIG_NFS_V4_2`, the header declares allocate/copy/deallocate/zero-range/llseek/layoutstats/clone/layouterror/copy-notify operations.
- It declares xattr operations: get, set, list, and remove.
- `nfs42_files_from_same_server()` compares NFS client server-owner major IDs.
- `nfs42_listxattr_xdrsize()` estimates XDR buffer size for listxattr replies.

## Control Flow
The header is declarative except for inline helpers. `nfs42_files_from_same_server()` maps input/output files to their NFS clients and compares server-owner identity. `nfs42_listxattr_xdrsize()` computes an upper-bound XDR length from a user buffer length and rounds it to a four-byte boundary.

## Dependencies
It depends on Linux xattr definitions and NFSv4 server-owner/client structures visible to consumers. The declared procedure implementations are outside this listed subset.

## Integration Points
NFSv4.2 procedure and file-operation code includes this header to expose advanced protocol operations. The xattr access mask helper in `internal.h` pairs with these xattr procedure declarations when `CONFIG_NFS_V4_2` is enabled.

## Risks
The listxattr sizing formula is an upper-bound assumption based on short attribute names; consumers must still respect actual XDR decode limits. The same-server helper compares owner identity, not pointer equality, which is appropriate for trunking but must match server-owner initialization.

## Test/Build Signals
Build signals include compilation with and without `CONFIG_NFS_V4_2`. Runtime signals include v4.2 copy/clone/allocate/deallocate/zero-range, layout stats/error reporting, xattr operations, server-owner comparison for copy, and listxattr buffer sizing under small and large buffers.
