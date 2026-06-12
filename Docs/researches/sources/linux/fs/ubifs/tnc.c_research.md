# Research: sources/linux/fs/ubifs/tnc.c

## Purpose
`tnc.c` implements the UBIFS Tree Node Cache, the in-memory cache of UBIFS indexing-tree znodes and leaf-node references. It provides lookup, insertion, replacement, deletion, range removal, inode removal, hashed-name collision handling, bulk-read preparation, GC membership checks, and commit failure cleanup.

The TNC represents the UBIFS B-tree in memory while preserving an always-recoverable old index on flash. Dirty and copy-on-write znode handling lets commit run while foreground operations continue.

## Important APIs and Data Structures
- Public lookup/read APIs include `ubifs_tnc_locate()`, `ubifs_tnc_lookup_nm()`, `ubifs_tnc_lookup_dh()`, `ubifs_tnc_get_bu_keys()`, `ubifs_tnc_bulk_read()`, and `ubifs_tnc_next_ent()`.
- Mutation APIs include `ubifs_tnc_add()`, `ubifs_tnc_add_nm()`, `ubifs_tnc_replace()`, `ubifs_tnc_remove()`, `ubifs_tnc_remove_nm()`, `ubifs_tnc_remove_dh()`, `ubifs_tnc_remove_range()`, and `ubifs_tnc_remove_ino()`.
- GC/index APIs include `ubifs_tnc_has_node()`, `is_idx_node_in_tnc()`, `ubifs_dirty_idx_node()`, and `dbg_check_inode_size()`.
- Lifecycle APIs include `destroy_old_idx()` and `ubifs_tnc_close()`.
- Core structures are `struct ubifs_znode`, `struct ubifs_zbranch`, the root `c->zroot`, per-zbranch `leaf` cache entries, the `c->old_idx` RB-tree, dirty/clean znode counters, `c->cnext` commit list links, and `c->bottom_up_buf`.

## Control Flow
Read lookup starts with `ubifs_lookup_level0()`, which descends from `c->zroot`, loading absent index znodes through `ubifs_load_znode()`, binary-searching branches, and handling the special case where hashed keys may have equivalent keys to the left. `ubifs_tnc_locate()` then reads the leaf node. For non-hashed keys it may drop `tnc_mutex` before media I/O and retry safely if GC may have moved the LEB; hashed keys keep the mutex because they may populate or consult the leaf-node cache.

Name lookup first tries ordinary key lookup. If the returned direntry/xentry name or double-hash cookie does not match, collision resolution walks neighboring equivalent keys with `tnc_prev()` and `tnc_next()`, reading entries as needed. Replay paths use fallible versions so dangling branches left by uncommitted GC can be removed without panicking.

Mutation uses `lookup_level0_dirty()` to locate a leaf znode and dirty every znode on the path. `dirty_cow_znode()` either marks a clean znode dirty and accounts old index dirt, or copies a znode that is currently part of a commit (`COW_ZNODE`). Inserts use `tnc_insert()` and split full znodes, including root split. Replacements and deletions free leaf-cache entries, add dirt for obsolete nodes, update branches, collapse empty znodes, and record old index positions when required for recovery.

Range and inode removal iterate through ordered keys, delete branches, and remove xattr entries plus their xattr inodes. Bulk-read preparation collects consecutive data-node branches in the same LEB and records a GC sequence; `ubifs_tnc_bulk_read()` reads the extent and validates every node, returning `-EAGAIN` if GC raced.

## Dependencies
`tnc.c` depends on key comparison and key construction helpers, znode loading and node reading from `tnc_misc.c`, lprops dirt accounting, write-buffer lookup, GC sequence fields, authentication/hash validation, replay state, debug checking, UBIFS name validation, and standard RB-tree/list/allocation/mutex primitives.

It depends heavily on `c->tnc_mutex` for tree stability, `c->commit_sem` coordination outside this file, and commit-state fields managed by `tnc_commit.c`.

## Integration Points
VFS inode and directory code use TNC lookup and mutation for file data, inode nodes, direntries, xattrs, and truncation. Journal replay uses fallible add/remove paths to reconcile on-flash changes after unclean shutdown. Garbage collection calls replace, membership, and dirty-index-node APIs when moving nodes or deciding whether scanned nodes are still live. `tnc_commit.c` consumes dirty znode state and old-index records produced here. `shrinker.c` frees clean loaded subtrees using helpers that assume this file's counter invariants.

## Risks
- Hash-collision handling is complex. Incorrect left/right traversal or parent-key correction can create duplicate, missing, or unreachable direntries.
- Copy-on-write during commit is essential. Modifying a `COW_ZNODE` in place would corrupt the committing index image.
- Old-index tracking is required for crash recovery and in-gap commit. Missing an obsolete index position can let UBIFS overwrite the old index before the new index is safely committed.
- Leaf-node cache pointers live inside zbranches and are freed on replacement/deletion. Lifetime assumptions require `tnc_mutex`.
- `ubifs_tnc_locate()` intentionally races with GC for non-hashed keys, relying on GC sequence checks and retry. Any change to GC sequence ordering can break this optimization.
- Dirty and clean znode counters are used by budgeting, commit, and shrinker code. Counter imbalance can cause leaks, reclaim bugs, or failed assertions on close.

## Test and Build Signals
- Build coverage should include double-hash, authentication/hash validation, fscrypt names, and debug TNC checking.
- Functional tests should cover ordinary lookup/add/remove/replace, znode splits and root splits, tree collapse after deletion, range removal, inode removal with xattrs, and directory hash collisions.
- Replay tests should cover dangling branches and fallible collision resolution.
- GC race tests should force `ubifs_tnc_locate()` and `ubifs_tnc_bulk_read()` to retry or return `-EAGAIN`.
- Commit concurrency tests should mutate TNC while commit has znodes on `cnext` and verify copy-on-write behavior.
