# Research: sources/linux/fs/xfs/scrub/findparent.c

## Purpose
`findparent.c` implements the online repair helper that discovers or confirms the parent directory of a directory inode. It supports full-filesystem directory scans, live updates through directory-entry hooks, special handling for root/unlinked directories, and a dcache shortcut.

## Important APIs/Data Structures
The private `struct xrep_findparent_info` carries the scrub context, directory currently being scanned, optional `xrep_parent_scan_info`, discovered parent inode, and whether the result is tentative. Public entry points are `__xrep_findparent_scan_start`, `xrep_findparent_scan`, `xrep_findparent_scan_teardown`, `xrep_findparent_scan_finish_early`, `xrep_findparent_confirm`, `xrep_findparent_self_reference`, and `xrep_findparent_from_dcache`.

## Control Flow
Scan setup initializes an `xchk_iscan` cursor, a mutex-protected result slot, and a dirent hook. `xrep_findparent_scan` iterates allocated inodes; for directory inodes it locks the data map, skips self/temp/metadata-tree mismatches, rejects sick or zapped directories, and walks entries via `xchk_dir_walk`. The dirent callback validates names, ignores dot entries, records a unique parent, and reports conflicting parents as corruption. Live update hooks update the recorded parent when already-scanned directories gain or lose links to the target.

## Dependencies
This file depends on XFS inode/cache, directory, parent pointer, health, exchange-map, tempfile, listxattr, and scrub common/repair/iscan/readdir helpers. It assumes callers have enabled `XCHK_FSGATES_DIRENTS` before installing hooks.

## Integration Points
Directory, parent pointer, and inode repair code can use this to confirm `..`, locate a missing parent, or stop a scan early. The result is consumed through `xrep_parent_scan_info::parent_ino`, protected by its mutex.

## Risks
Correctness depends on lock ordering and live update coverage because the target inode ILOCK cannot be held through a whole filesystem scan. Sick or zapped directories make the result unreliable. Multiple non-dot parents are treated as corruption.

## Test/Build Signals
Build coverage requires online repair and scrub with directory hooks. Useful runtime signals are tracepoints `trace_xrep_findparent_*`, `-EFSCORRUPTED` for duplicate/bad entries, `-EBUSY` for zapped directories, and termination propagation from `xchk_should_terminate`.
