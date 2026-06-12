# Research: sources/linux/include/uapi/linux/quota.h

## Purpose
Defines filesystem quota command encoding, quota formats, quota payload structs, flags, and quota warning netlink attributes.

## Important APIs/Data Structures
Important items include `QCMD`, quota types (`USRQUOTA`, `GRPQUOTA`, `PRJQUOTA`), commands (`Q_SYNC`, `Q_QUOTAON`, `Q_GETQUOTA`, `Q_SETQUOTA`, `Q_GETNEXTQUOTA`), format constants, `struct if_dqblk`, `struct if_nextdqblk`, `struct if_dqinfo`, and quota netlink command/attribute enums.

Source inventory: 0 struct declarations, 0 named or anonymous enum declarations, 0 macro definitions, and 0 ioctl-style command encodings. Representative structs: `if_dqblk`, `if_nextdqblk`, `if_dqinfo`. Representative enums: none found in this header. Representative macros: `_UAPI_LINUX_QUOTA_`, `__DQUOT_VERSION__`, `MAXQUOTAS`, `USRQUOTA`, `GRPQUOTA`, `PRJQUOTA`, `INITQFNAMES`, `SUBCMDMASK`, `SUBCMDSHIFT`, `QCMD`, `Q_SYNC`, `Q_QUOTAON`, `Q_QUOTAOFF`, `Q_GETFMT`, `Q_GETINFO`, `Q_SETINFO`.

## Control Flow
Userspace calls the quota syscall with a `QCMD`-encoded command and type, passing quota info or block structures; the kernel reads, updates, or reports quota state and may send netlink warnings for limit events.

## Dependencies
Includes `linux/types.h`; ioctl-style command composition is macro-based rather than `_IO*` encoded. Direct includes: `linux/types.h`. Include guard: `_UAPI_LINUX_QUOTA_`.

## Integration Points
Used by quota tools, filesystem quota implementations, project quotas, VFS quota code, and quota warning netlink listeners.

## Risks
Command values, quota type numbering, field masks, and grace/limit units are persistent ABI. Incorrect `dqb_valid` or `dqi_valid` masks can cause partial updates to be misapplied.

## Test/Build Signals
Signals include quota-tools compile tests, filesystem quota selftests, get/set/nextquota round trips, netlink warning decode tests, and project-quota coverage.
