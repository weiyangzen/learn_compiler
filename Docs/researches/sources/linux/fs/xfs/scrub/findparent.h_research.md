# Research: sources/linux/fs/xfs/scrub/findparent.h

## Purpose
`findparent.h` declares the shared state and API for directory-parent discovery used by XFS online repair. It exposes a scanner abstraction that combines inode iteration with directory-entry live updates.

## Important APIs/Data Structures
`struct xrep_parent_scan_info` holds the scrub context, `struct xchk_iscan` cursor, `struct xfs_dir_hook` for dirent updates, a mutex, the discovered `parent_ino`, and a `lookup_parent` flag. The API includes `__xrep_findparent_scan_start`, inline `xrep_findparent_scan_start`, `xrep_findparent_scan`, `xrep_findparent_scan_teardown`, `xrep_findparent_scan_found`, `xrep_findparent_scan_finish_early`, `xrep_findparent_confirm`, `xrep_findparent_self_reference`, and `xrep_findparent_from_dcache`.

## Control Flow
Callers allocate a `xrep_parent_scan_info`, start it with optional custom notifier support, run or finish the scan, and tear it down. Updates to the discovered parent flow through `xrep_findparent_scan_found`, which serializes writes with `pscan->lock`.

## Dependencies
The header depends on scrub context types, the live inode scanner, XFS directory hooks, mutexes, and XFS inode number types supplied by included scrub/XFS headers in users.

## Integration Points
Repair modules can use the default live update notifier or provide a custom one through `__xrep_findparent_scan_start`. Directory tree and parent pointer repair code can use confirmation, dcache lookup, or root/unlinked self-reference helpers.

## Risks
Callers must pair start and teardown to remove hooks and destroy mutex/iscan state. Consumers must respect the mutex discipline for `parent_ino`; reading results without appropriate inode relocking can race with live updates.

## Test/Build Signals
Compile-time signal is availability of `struct xchk_iscan` and `struct xfs_dir_hook`. Runtime confidence comes from exercising start/scan/finish/teardown paths under concurrent directory renames and link updates.
