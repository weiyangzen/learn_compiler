# Research: sources/linux/fs/xfs/scrub/dirtree_repair.c

## Purpose
`dirtree_repair.c` repairs directory tree structure problems found by parent-pointer path validation. It removes unwanted incoming directory entries and parent pointers, resets dotdot to a surviving parent when needed, and adopts parentless directories into the orphanage.

## Important APIs/Data Structures
- `xrep_setup_dirtree()` ensures the orphanage exists for possible adoption.
- `xrep_dirtree()` is the main repair entry point.
- Fate decision helpers (`xrep_dirtree_delete_all_paths`, `xrep_dirtree_keep_one_good_path`, `xrep_dirtree_keep_one_suspect_path`, `xrep_dirtree_decide_fate`) convert check outcomes into delete/adopt actions.
- `xrep_dirtree_delete_path()` and `xrep_dirtree_unlink()` remove a parent directory entry pointing to the scrub target.
- `xrep_dirtree_adopt()` and `xrep_dirtree_move_to_orphanage()` create a new orphanage parent path.
- `xrep_dirtree_purge_dentry()` invalidates removed child dentries in the VFS dcache.

## Control Flow
Repair locks the dirtree scan state, decides which path should survive, and marks excess paths for deletion. For each delete path, it loads the first step, grabs the parent inode, drops scan/ILOCK/transaction resources, locks parent and child IOLOCKs, allocates a remove transaction, checks for stale scan data, updates path outcome, optionally resets dotdot, drops link counts, removes the directory entry, removes the parent pointer, sends a dir update hook notification, purges the dcache, and commits.

If no path survives and adoption is possible, repair drops current resources, locks orphanage and child, allocates an adoption transaction, computes a name, appends an adoption path so hooks can observe it, moves the child, commits, and reacquires the original scan resources. If any operation returns stale, repair rescans paths and retries.

## Dependencies
This file depends on directory operations, parent-pointer removal, link count updates, orphanage/adoption helpers, readdir/dcache helpers, transactions, inode locks, xino/xfarray/xfblob path state, and shared dirtree helpers.

## Integration Points
It is invoked after `dirtree.c` has built and evaluated path data. Live directory update hooks in the check context observe repair-created unlink/adoption transitions and advance path outcomes. Orphanage support is shared with directory repair.

## Risks
Repair manipulates namespace links and link counts, so stale detection and lock ordering are critical. Deleting an incoming edge can leave the target parentless, requiring dotdot fallback and possible orphanage adoption. Dcache purging must only target directory dentries. If orphanage adoption is unavailable, otherwise repairable parentless cases become corruption failures.

## Test/Build Signals
Tests should cover deleting direct self-parent links, deleting extra good paths, deleting extra suspect paths, retaining one parent and resetting dotdot, adopting directories with zero valid paths, stale scan retry during concurrent rename, parent-pointer removal failures, dcache purge behavior, and link count updates. Tracepoints under `xrep_dirtree_*` and `xrep_dirpath_*` indicate decisions and namespace edits.
