# Research: sources/linux/fs/ubifs/commit.c

## Purpose
`commit.c` manages UBIFS commits. A commit writes the current index and LEB-property state, empties the journal, updates the master node, and preserves recoverability by keeping the old index intact until the new state is durable.

## Important APIs/data structures
Important functions include `ubifs_bg_thread()`, `ubifs_commit_required()`, `ubifs_request_bg_commit()`, `ubifs_run_commit()`, `ubifs_gc_should_commit()`, `dbg_old_index_check_init()`, and `dbg_check_old_index()`. Internal helpers include `nothing_to_commit()`, `do_commit()`, `run_bg_commit()`, and `wait_for_commit()`. Key state includes `commit_sem`, `cs_lock`, `cmt_state`, `cmt_wq`, `need_bgt`, journal heads, `cmt_no`, `mst_node`, log tail/head fields, TNC root, LPT positions, orphan state, and debug old-index metadata.

## Control flow
`do_commit()` requires `commit_sem` held for writing. It first rejects read-only error state and skips flash I/O if `nothing_to_commit()` finds clean TNC and LPT state. Commit start synchronizes all journal write buffers, increments commit number, starts GC, log, TNC, LPT, and orphan commit phases, records LEB-property stats, then releases `commit_sem`. Commit end writes TNC, LPT, and orphan data, verifies the old index in debug mode, updates master-node fields, completes log commit/post-commit, finishes GC and LPT post-commit, then returns to `COMMIT_RESTING`. Failures mark `COMMIT_BROKEN` and switch UBIFS read-only.

The background thread sleeps until `need_bgt`, syncs background write buffers, and runs background commits. Foreground `ubifs_run_commit()` upgrades background commits to required, waits if one is running, or takes `commit_sem` and runs a required commit itself.

## Dependencies
This file depends on UBIFS log, TNC, LPT, GC, orphan, write-buffer, lprops, master-node, debug, kthread, freezer, waitqueue, and locking infrastructure.

## Integration points
Budgeting calls `ubifs_run_commit()` when writeback/GC cannot make space. GC asks `ubifs_gc_should_commit()`. Sync/remount/recovery paths can force required commits. The background thread is part of mounted UBIFS runtime maintenance.

## Risks
Commit state transitions are concurrency-sensitive. Releasing `commit_sem` between start and end allows user activity but requires all modules to preserve consistency. Failure after partial commit must reliably set read-only mode. Debug old-index checks allocate and traverse on-flash index nodes and must not corrupt normal flow.

## Test/build signals
Signals include UBIFS mount/write/sync/unmount tests, power-cut recovery, full-filesystem stress that forces GC and commit, background thread freezer behavior, forced read-only on commit error, and debug index-check configurations.
