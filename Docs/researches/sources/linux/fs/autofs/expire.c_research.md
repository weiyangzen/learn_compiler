# Research: sources/linux/fs/autofs/expire.c

## Purpose
This file implements autofs expiration selection and coordination. It decides whether direct, indirect, tree, leaf, mountpoint, and symlink dentries are idle enough to expire, marks the selected autofs_info state, and drives the daemon-facing expire ioctls.

## Important APIs/Data Structures
Key exported entry points are `autofs_expire_wait`, `autofs_expire_run`, `autofs_do_expire_multi`, and `autofs_expire_multi`. The file works mainly with `struct autofs_sb_info`, `struct autofs_info`, `struct dentry`, `struct vfsmount`, `struct path`, and autofs flags such as `AUTOFS_INF_WANT_EXPIRE`, `AUTOFS_INF_EXPIRING`, `AUTOFS_EXP_FORCED`, `AUTOFS_EXP_IMMEDIATE`, and `AUTOFS_EXP_LEAVES`.

## Control Flow
Expiration starts by scanning candidates with `autofs_expire_direct` for trigger mounts or `autofs_expire_indirect` for root children. Helpers walk positive dentries under `lookup_lock`, test busy state with `may_umount_tree`, `d_count`, and autofs private counters, then apply timeout checks through `autofs_can_expire`. A selected dentry is first marked `WANT_EXPIRE`, RCU is synchronized, then the busy checks are repeated before `EXPIRING` is committed and `expire_complete` is initialized. Expire completion clears both state bits and wakes waiters.

## Dependencies
It depends on autofs private helpers from `autofs_i.h`, VFS dentry traversal and mount APIs, jiffies-based timeout checks, RCU synchronization, spinlocks, and completion primitives. It calls `autofs_wait` to notify/wait for the daemon on multi-expire paths.

## Integration Points
`root.c` calls `autofs_expire_wait` during path management and dispatches `AUTOFS_IOC_EXPIRE`/`AUTOFS_IOC_EXPIRE_MULTI` to this file. The wait queue implementation in `waitq.c` supplies daemon synchronization. The dentry private data initialized in `inode.c` and maintained in `root.c` is the state carrier for expiration.

## Risks
The risky areas are races between path walk references, expire selection, dentry unhashing, submount checks, and daemon responses. Incorrect refcount allowance in busy checks can expire active paths or leak stale dentries. Forced expiration deliberately shifts busy mount handling to userspace, so callers must distinguish forced from normal expiry.

## Test/Build Signals
Build coverage requires autofs enabled and exercises symbols referenced from `root.c` and `waitq.c`. Runtime signals include successful `AUTOFS_IOC_EXPIRE_MULTI` loops returning `-EAGAIN` when no entries remain, waiters receiving completion, and no spurious remounts or stale dentries during concurrent lookup and expire.
