# Research: sources/linux/fs/xfs/scrub/dirtree.c

## Purpose
`dirtree.c` validates the tree structure of XFS directories using parent pointers. It walks each parent-pointer path from a directory upward toward its root, detects loops, multiple parents, disconnected paths, stale scan data, and corrupt parent pointers, then reports directory tree corruption or incomplete scans.

## Important APIs/Data Structures
- `xchk_setup_dirtree()` enables directory hooks, optionally sets up repair, allocates `struct xchk_dirtree`, staging arrays/blobs, and inode resources.
- `xchk_dirpath_append()` records one parent-pointer step in the shared path arrays.
- `xchk_dirtree_find_paths_to_root()` creates path contexts and walks each path upward.
- `xchk_dirtree_evaluate()` summarizes path outcomes into good/suspect/bad counts.
- `xchk_dirtree()` is the scrub entry point.
- `xchk_dirtree_parentless()` identifies roots and unlinked directories that should have no parents.
- The live update hook `xchk_dirtree_live_update()` marks path data stale if concurrent dirent changes touch scanned paths.

## Control Flow
Setup records root and scan inode numbers, installs a directory update hook, and takes the scan mutex. The path finder clears prior state, scans parent-pointer xattrs on the target directory to create one `xchk_dirpath` per parent, then reloads each first step and walks upward. Walking drops the target ILOCK while retaining IOLOCK, locks each parent directory, validates generation/type/link/tree membership, detects reaching root, self-ancestry, and loops, and scans the next parent pointer.

If a directory update hook observes a change to any recorded parent-child-name step, it sets `stale`, causing the scan to restart. Final evaluation compares path outcomes against whether the directory should be parentless and sets corruption/xref flags as needed.

## Dependencies
This file depends on parent-pointer xattrs, directory update hooks, inode and attr locking, xino bitmaps, xfarray/xfblob storage, readdir/listxattr helpers, orphanage/repair setup, and scrub common helpers for inode acquisition, zapped checks, and flagging.

## Integration Points
Repair state and functions in `dirtree_repair.c` reuse the same path structures and outcomes. Directory repair and dirtree scrub both rely on `xchk_dir_looks_zapped` and `xchk_pptr_looks_zapped` to avoid scanning invalid metadata. Hook gating is enabled through `xchk_fsgates_enable`.

## Risks
The algorithm assumes parent pointers are enabled and sufficiently healthy to walk. It can restart indefinitely on active rename/link churn until termination is requested. Stale detection depends on exact path step matching. Path depth and parent count are bounded by `XFS_MAXLINK`; exceeding that converts to corruption/xref failure. Dropping ILOCK during upward walks requires careful revalidation of first-step parent pointers.

## Test/Build Signals
Tests should cover clean single-parent paths, directory roots, unlinked directories, direct self-parent, ancestor loops, multiple parents, disconnected/no-parent cases, bad generation, parent not a directory, unlinked parent, cross-tree parent, zapped attr fork, live rename invalidation/retry, and excessive path counts/depth. Tracepoints under `xchk_dirtree_*` and `xchk_dirpath_*` are the main runtime signal.
