# Research: sources/linux/include/linux/nfs4.h

## Purpose
Defines NFSv4 protocol constants, operation numbers, status codes, attribute bitmasks, state IDs, ACL structures, pNFS layout enums, callback op numbers, and client operation indices.

## Important APIs/Data Structures
Important structures include `nfs4_ace`, `nfs4_acl`, `nfs4_label`, `nfs4_stateid`, `nfs4_sessionid`, `nfs4_deviceid`, `nfs4_op_map`, `nfs42_netaddr`, and `nl4_server`. Enums cover protocol operations, error codes, file types, open/create/lock/delegation modes, file attributes, pNFS layout/volume/extents, xattr options, recall masks, and callback operations. `seqid_mutating_err()` classifies errors that do not mutate sequence IDs.

## Control Flow
This header supplies the constants used by NFSv4 compound request encoding, reply decoding, error handling, state recovery, pNFS layout control, and callback dispatch. Inline control flow is limited to `seqid_mutating_err()`.

## Dependencies
Depends on lists, uid/gid types, UAPI NFSv4 constants, SUNRPC message protocol, and generated NFSv4.1 XDR definitions.

## Integration Points
Used by NFSv4 client, server, XDR, pNFS, ACL, security label, xattr, and callback code. Operation index ordering is tied to `/proc/net/rpc/nfs` statistics expectations.

## Risks
Protocol numeric values are ABI/wire-format sensitive and must not drift. The client operation enum is append-only by documented contract. Attribute bit word calculations must stay in the correct 32-bit word. Misclassifying sequence-ID errors can break state recovery.

## Test/Build Signals
Build NFSv4.0/4.1/4.2 variants. Tests should cover compound ops, state recovery errors, ACL/security label encoding, pNFS layout operations, xattr ops, callbacks, and proc RPC stats ordering.
