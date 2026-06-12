# Research: sources/linux/fs/orangefs/dcache.c

## Purpose
This file implements OrangeFS dentry revalidation. It decides whether cached positive and negative dentries remain valid by consulting local dentry timeouts, server lookup results, and inode change checks.

## Important APIs and Data Structures
The main operation is `orangefs_d_revalidate()`, installed as `.d_revalidate` in `orangefs_dentry_operations`. Helper `orangefs_revalidate_lookup()` allocates an `ORANGEFS_VFS_OP_LOOKUP` operation, fills lookup fields, calls `service_operation()`, and compares returned handles with cached inode handles using `match_handle()`.

## Control Flow
If the dentry timeout stored in `dentry->d_fsdata` has not expired, revalidation succeeds immediately. RCU revalidation after timeout returns `-ECHILD`. Root dentries bypass server validation. For other dentries, the file issues a no-follow lookup against the parent OrangeFS reference. Positive dentries are kept only if the lookup succeeds and returns the same handle. Negative dentries are kept only when lookup returns `-ENOENT`. Successful lookup refreshes the dentry timeout. Positive dentries then call `orangefs_inode_check_changed()` to validate inode attributes.

## Dependencies
The file depends on `orangefs-kernel.h` for inode/private-data helpers, dentry timeout helpers, operation allocation, and service calls. It also depends on OrangeFS lookup upcall/downcall structures and VFS dentry revalidation semantics.

## Integration Points
`orangefs_dentry_operations` is referenced from the wider OrangeFS superblock/dentry setup. Name lookup in `namei.c` sets dentry timeouts, while this file refreshes or invalidates cached dentries as VFS path walks revisit them.

## Risks
Timeout-based caching means changes on other clients may remain hidden until `orangefs_dcache_timeout_msecs` expires. Negative dentry handling is sensitive: any result other than `-ENOENT` invalidates the negative dentry. The revalidation path cannot run in RCU mode after timeout, forcing path walk fallback. Server or daemon unavailability can drop dentries and increase lookup churn.

## Test and Build Signals
Build requires dentry operation support and OrangeFS operation definitions. Runtime tests should cover positive lookup cache hits, negative lookup caching, cross-client create/delete visibility after timeout expiry, root dentry behavior, `LOOKUP_RCU` fallback, and stale handle detection through `match_handle()`.
