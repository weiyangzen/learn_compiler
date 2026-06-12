# Research: sources/linux/include/linux/quota.h

## Purpose
This header defines the core VFS quota data model, quota identifiers, in-memory dquot state, quota control payloads, operation tables, and per-superblock quota bookkeeping.

## Important APIs/data structures
`enum quota_type` distinguishes user, group, and project quotas. `struct kqid` stores a typed quota ID backed by `kuid_t`, `kgid_t`, or `kprojid_t`; helpers create typed IDs and map them through user namespaces. `struct mem_dqblk` stores usage, limits, and grace timers. `struct mem_dqinfo`, `struct dquot`, `struct quota_format_ops`, `struct dquot_operations`, `struct qc_dqblk`, `struct qc_state`, `struct qc_info`, `struct quotactl_ops`, `struct quota_format_type`, and `struct quota_info` define quota runtime state and interfaces. Flags cover dirty state, warning state, accounting, limit enforcement, suspension, system quota files, negative usage, and dirty-list handling.

## Control flow
Filesystem quota flow starts with format registration, quota file loading, and per-superblock `quota_info` setup. Dquot lookup/allocation populates `struct dquot`; filesystem operations update usage through dquot operations; quotactl requests exchange `qc_*` structures with userspace. Dirty bits and `dq_data_lock` coordinate state updates.

## Dependencies
The header depends on kernel user/group/project ID types, percpu counters, locking, list/hash nodes, VFS superblocks, modules, paths, and quota format constants. User namespace mapping is central to `kqid` conversion.

## Integration points
It is the common contract between the VFS quota layer, filesystem-specific quota formats, quotactl implementations, netlink warning delivery, and project quota support.

## Risks
Quota ID type mismatches can charge the wrong entity. Limit flags are bit-positioned by quota type, so incorrect shifts change accounting semantics. Locking comments on fields are important; bypassing them risks stale usage or lost dirty state.

## Test/build signals
Signals include quota-enabled VFS builds, filesystem quota mount/remount tests, quotactl get/set coverage, user namespace ID mapping tests, project quota tests, and quota warning delivery when netlink support is enabled.
