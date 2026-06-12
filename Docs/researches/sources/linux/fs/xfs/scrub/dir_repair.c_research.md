# Research: sources/linux/fs/xfs/scrub/dir_repair.c

## Purpose
`dir_repair.c` rebuilds corrupt XFS directories by constructing a replacement temporary directory, replaying salvage or parent-pointer-derived entries into it, atomically exchanging directory data forks, fixing link counts, and optionally moving parentless directories to the orphanage.

## Important APIs/Data Structures
- `struct xrep_dirent` records a staged add/remove operation, target inode, name cookie, name length, and file type.
- `struct xrep_dir` stores staging arrays/blobs, temporary exchange state, reusable DA args, parent scan state, orphanage adoption context, found subdir/dirent counts, adoption flag, and name buffers.
- `xrep_setup_directory()` enables dirent hooks, creates orphanage/tempfile resources, and allocates repair state.
- `xrep_directory()` is the main repair entry point.
- Salvage path: `xrep_dir_find_parent`, `xrep_dir_recover_sf`, `xrep_dir_recover`, `xrep_dir_find_entries`.
- Parent-pointer path: `xrep_dir_scan_dirtree`, `xrep_dir_scan_file`, `xrep_dir_scan_pptr`, `xrep_dir_live_update`.
- Commit path: `xrep_dir_replay_updates`, `xrep_dir_finalize_tempdir`, `xrep_dir_swap`, `xrep_dir_rebuild_tree`, `xrep_dir_move_to_orphanage`.

## Control Flow
Repair requires rmapbt and exchange-range support. Setup creates staging memory and starts a parent scan, using live dirent hooks when parent pointers are enabled. Without parent pointers, it finds the parent by self-reference, dcache, dotdot lookup, or filesystem scan, then salvages plausible entries from shortform or data blocks. With parent pointers, it scans all files for parent pointer records that refer to the repaired directory and for child dirents that identify dotdot.

Staged entries are flushed periodically to a temporary directory to bound memory. Finalization drains pending updates, computes exchange reservation, locks both directories, resets the tempdir dotdot entry, converts local forks if needed, updates link count/unlinked-list state, exchanges contents, resets the tempdir, and adopts the directory if no parent was found.

## Dependencies
This file depends on XFS directory operations, bmap/exchange range, temporary file/exchange repair helpers, reaping, parent-pointer scanning, inode scan, xattr listing, orphanage/adoption helpers, xfarray/xfblob staging, quota/transaction reservations, and scrub common lock/transaction helpers.

## Integration Points
`xchk_setup_directory()` calls `xrep_setup_directory()` before scrub setup when repair is possible. `xrep_directory()` is invoked after scrub reports repairable directory damage. Live dirent hooks coordinate with concurrent updates and keep the temporary directory consistent during long parent-pointer scans.

## Risks
Repair intentionally drops and retakes locks during scans and flushes, so stale data must be captured by hooks or revalidated. Salvage mode can only recover plausible entries from damaged blocks and may lose entries. Parent-pointer mode relies on complete parent pointer metadata and aborts on zapped attr/dir forks. Atomic exchange changes directory storage and can disrupt readdir cursors. Link count and unlinked-list updates must be correct to avoid unreachable or overlinked directories.

## Test/Build Signals
Tests should cover repair refusal without rmapbt/exchange-range, shortform salvage, data-block salvage, parent-pointer reconstruction, live updates during scan, periodic staging flushes, local-to-block conversion, atomic exchange, link count reset, unlinked directory behavior, orphanage adoption, and tempdir cleanup. Tracepoints under `xrep_dir_*` provide staging, replay, scan, and exchange signals.
