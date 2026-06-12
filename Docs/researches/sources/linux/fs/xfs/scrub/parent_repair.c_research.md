# Research: sources/linux/fs/xfs/scrub/parent_repair.c

## Purpose
This file repairs parent relationship metadata. Without parent pointers it repairs directory dotdot values; with parent pointers it rebuilds the target inode's parent-pointer xattrs from a live filesystem directory scan, copies non-parent xattrs, swaps the rebuilt attr fork into place, and may move parentless files to the orphanage.

## Important APIs/Data Structures
The setup and repair entry points are `xrep_setup_parent` and `xrep_parent`. `struct xrep_parent` is the central state object: it holds parent-pointer update arrays/blobs, non-pptr xattr arrays/blobs, temporary exchange state, findparent scan state, orphanage adoption state, name buffers, xattr scratch buffers, and counters. `struct xrep_pptr` records staged add/remove parent-pointer updates; `struct xrep_parent_xattr` records staged non-parent xattrs.

## Control Flow
Setup enables dirent gates, creates a temporary file, and tries to prepare the orphanage. Repair first sets up either findparent scanning or full parent-pointer rebuild structures. Parent-pointer repair scans every directory for entries pointing to the target, stashes parent add/remove updates, handles live dirent updates through hooks, copies non-parent xattrs, replays parent updates into the temp file, ensures attr forks, atomically exchanges attr fork mappings, and resets the temporary fork. Tree repair then adopts parentless files if possible, resets directory dotdot, and updates nondirectory nlink/unlinked-list state after rebuilt parent pointers.

## Dependencies
This file depends on `findparent`, `readdir`, `listxattr`, temp files, temp exchange, xattr repair, orphanage/adoption, inode scans, live directory hooks, rmapbt, exchange-range support, and transaction/defer machinery.

## Integration Points
It consumes helpers from `parent.c` indirectly through scrub setup expectations and zapped attr semantics. It uses `orphanage.c` to reconnect parentless files. It uses `xrep_xattr_swap` and `xrep_reap_ifork`-style cleanup paths through attr repair/tempexch support to commit rebuilt xattrs.

## Risks
The largest risks are live directory changes during rebuild, attr updates racing with xattr copy, memory growth from many hardlinks or xattrs, losing the target's parent while locks are dropped, and feature requirements. The code gates parent-pointer repair on rmapbt and exchange-range support and restarts xattr copying if live parent-pointer updates make the staged copy stale.

## Test/Build Signals
Build requires online repair and parent-pointer related helpers. Runtime signals include `-EOPNOTSUPP` without rmapbt or exchange-range, tracepoints for stashing/replaying parent updates and xattrs, successful tempfile exchange, and final `xrep_defer_finish`.
