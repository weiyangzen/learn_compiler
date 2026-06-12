# Research: sources/linux/fs/xfs/scrub/dirtree.h

## Purpose
`dirtree.h` defines the shared state model for directory tree validation and repair. It describes parent-pointer path steps, path outcomes, aggregate evaluation results, and the full `struct xchk_dirtree` context used by both `dirtree.c` and `dirtree_repair.c`.

## Important APIs/Data Structures
- `struct xchk_dirpath_step` stores a parent link name cookie/length and `xfs_parent_rec`.
- `enum xchk_dirpath_outcome` covers check outcomes (`SCANNING`, `DELETE`, `CORRUPT`, `LOOP`, `STALE`, `OK`) and repair-progress outcomes (`DELETING`, `DELETED`, `ADOPTING`, `ADOPTED`).
- `struct xchk_dirpath` tracks one path's first/second step indexes, seen inode bitmap, step count, path number, and outcome.
- `struct xchk_dirtree_outcomes` summarizes bad, suspect, good paths and adoption needs.
- `struct xchk_dirtree` contains scrub context, root/scan/parent inode numbers, parent-pointer scratch data, adoption state, live update hook, mutex-protected path storage, stale/aborted bits, and name buffers.
- Iteration macros provide safe and unsafe traversal of `path_list`.

## Control Flow
The check code fills `path_steps` and `path_names` while walking upward from each parent pointer. Repair code reads the same first-step data to delete or retain incoming edges and may append adoption paths. The mutex protects path state from live update hooks and repair transitions.

## Dependencies
The header depends on xfarray/xfblob cookies, parent pointer records and args, xino bitmaps, directory hooks, adoption repair state, XFS names, inodes, and scrub context.

## Integration Points
`dirtree.c` owns path discovery and evaluation; `dirtree_repair.c` owns modification decisions and uses the shared enum states so live hooks can recognize repair-created updates. `xchk_dirtree_parentless`, `xchk_dirtree_find_paths_to_root`, `xchk_dirpath_append`, and `xchk_dirtree_evaluate` are exported between the two files.

## Risks
The repair and scrub state machines share one enum, so adding outcomes requires auditing both check and repair logic. `first_step` and `second_step` assume path steps for a path are appended sequentially after the first step. Live update callbacks can outlive `sc->ip`, so `scan_ino` must remain valid until cleanup removes the hook.

## Test/Build Signals
Compilation should verify shared declarations between dirtree check and repair. Runtime coverage should show correct path counts, outcome transitions, stale invalidation, and repair-progress transitions during adoption or deletion hooks.
