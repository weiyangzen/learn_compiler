# Research: sources/linux/fs/xfs/scrub/attr_repair.c

## Purpose
This file repairs extended attribute metadata by salvaging valid attribute names and values, replaying them into a temporary file, and atomically exchanging the rebuilt attr fork into the target inode. It also handles live parent-pointer updates during repair.

## Important APIs and Data Structures
- `xrep_setup_xattr` creates a temporary regular file and enables dirent update gates when parent pointers exist.
- `struct xrep_xattr_key` stores blob cookies, flags, and name/value lengths for salvaged attrs.
- `struct xrep_xattr` holds tempfile exchange state, xattr `xfarray`/`xfblob` stores, parent-pointer update staging, hook state, and scratch names.
- `xrep_xattr`, `xrep_xattr_reset_fork`, `xrep_xattr_reset_tempfile_fork`, and `xrep_xattr_swap` are externally important repair functions.

## Control Flow
Repair first verifies that the inode has attrs and that rmapbt and exchange-range support exist. It initializes xattr scan state, buffers, arrays, blobs, and parent-pointer hooks. Salvage scans shortform attrs directly or walks attr fork mappings and buffer cache candidates for leaf blocks, saving only names and values that pass validation. Stashed attrs are periodically flushed to the tempfile with normal `xfs_attr_set` operations. Parent pointer directory updates are captured, stashed, and replayed into the tempfile before the final exchange. Finally, repair either resets an empty attr fork or swaps the tempfile attr fork into the target and reaps the old tempfile fork.

## Dependencies
The file depends on attr leaf/remote helpers, scrub xattr buffers, tempfile and tempexch repair helpers, xfile arrays/blobs, parent pointer APIs, directory update hooks, bmap/reap helpers, ACL cache invalidation, transaction rolling, and inode lock choreography.

## Integration Points
`attr.c` calls `xrep_setup_xattr` when repair is possible. Higher-level repair code can call `xrep_xattr_reset_fork`, `xrep_xattr_reset_tempfile_fork`, and `xrep_xattr_swap` through `attr_repair.h`. The tempfile exchange integrates with `xfs_exchmaps` and invalidates ACL caches after rebuilding attrs.

## Risks
Remote attr buffers can alias multiblock buffers, and the file notes this as a known complexity. Live parent-pointer updates can abort repair if staging fails. Salvage intentionally drops incomplete, invalid, duplicate, or unreadable attrs, so repair is best-effort recovery. Lock and transaction transitions are delicate because normal attr operations allocate their own transactions.

## Test and Build Signals
Build signals include online repair, parent pointers, exchange-range, tempfile, xfile, and attr remote support. Runtime tests should cover shortform and leaf attr salvage, remote value salvage failures, duplicate attr insertion, parent pointer live-update replay, empty attr fork reset, local-to-local copyout, and block-mapping exchange.
