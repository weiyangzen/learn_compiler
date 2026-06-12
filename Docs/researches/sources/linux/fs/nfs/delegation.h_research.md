# Research: sources/linux/fs/nfs/delegation.h

## Purpose
`delegation.h` declares the NFS delegation data structure and the public delegation-management interface used by NFSv4 client, callback, open, lock, attribute, and recovery code. It also provides inline helpers for common delegation capability checks.

## Important APIs/Data Structures
- `struct nfs_delegation` contains hash and per-server list links, credentials, inode pointer, stateid, delegation type, write space limit, cached change attribute, flags, refcount, lock, return/LRU list node, and RCU head.
- Flag enum values track reclaim, return-if-closed, referenced, returning, revoked, test-expired, and delegated-time support.
- Core APIs cover setting/reclaiming/returning/evicting delegations, finding delegated inodes, expiring/returning groups of delegations, removing bad delegations, and copying/refreshing delegation stateids.
- Inline helpers such as `nfs_have_write_delegation()`, `nfs_have_delegated_atime()`, and `nfs_have_directory_delegation()` delegate to `NFS_PROTO(inode)->have_delegation()`.
- `directory_delegations` is declared as a global policy toggle.
- `NFS_DELEGATION_FLAG_TIME` requests delegated time-attribute support when checking delegations.

## Control Flow
1. NFSv4 code includes this header to attach a delegation to an inode and later query whether a read/write/time delegation is valid.
2. Callback and recovery paths use declared return, expire, reclaim, and bad-stateid helpers to move delegation state through the state manager.
3. I/O and attribute paths use inline checks to decide when local cache state or delegated timestamps can be trusted.
4. Directory-related code may request a directory delegation by setting `NFS_INO_REQ_DIR_DELEG` and checks actual availability with `nfs_have_directory_delegation()`.

## Dependencies
- Most declarations are gated by `CONFIG_NFS_V4`, but common delegated timestamp helpers and inline checks remain outside that block.
- Depends on NFS inode/protocol macros such as `NFS_PROTO()`, `NFS_I()`, and delegation-capable RPC ops.
- Uses kernel list, hlist, RCU, refcount, credential, inode, and stateid types.
- Declares NFSv4 procedure hooks implemented outside this file, including delegation return and delegated open/lock recall operations.

## Integration Points
- Implemented primarily by `delegation.c`, with procedure hooks implemented by NFSv4 operation code.
- Included by callback processing for CB_RECALL/CB_GETATTR, by client/server lifecycle code for delegation hash allocation, and by file/attribute code for delegation checks.
- The inline helpers are part of the broader NFS cache-coherency contract.

## Risks
- Callers must observe ownership rules: functions returning `struct nfs_delegation *` generally require `nfs_put_delegation()`.
- Inline helpers call protocol operations through `NFS_PROTO(inode)` and assume the inode's NFS ops are initialized.
- Flag semantics are shared with `delegation.c`; adding or reordering flags without updating implementation code can corrupt behavior.
- The header exposes many recovery and return primitives, so misuse by callers can cause premature delegation return or missed recovery.

## Test/Build Signals
- Compile both NFSv4-enabled and disabled configurations to validate conditional declarations.
- Static checking should verify every `nfs4_get_valid_delegation()` caller drops references and that inline helpers are only called on NFS inodes.
