# Research: sources/linux/fs/gfs2/glock.c

## Purpose

`glock.c` implements the GFS2 glock cache and lock state machine. It owns glock lookup/allocation, reference counting, holder queueing, local compatibility checks, DLM lock conversion, asynchronous completion handling, demotion, LRU/shrinker disposal, iopen delete work, unmount cleanup, withdrawal cleanup, and debugfs inspection.

This is the core concurrency file for the subset. Other files acquire glocks through the API declared in `glock.h`; this file decides when those requests can be granted and when cluster lock state must change.

## Important APIs/Data Structures

- Global glock cache:
  - `gl_hash_table`: rhashtable keyed by `struct lm_lockname`.
  - `ht_parms`: key/head offsets and sizing hints.
  - `glock_wait_table`: wait queues used while racing with dead glock removal.
- LRU and shrinker:
  - `lru_list`, `lru_count`, `lru_lock`.
  - `gfs2_scan_glock_lru()`, `gfs2_dispose_glock_lru()`, and shrinker callbacks demote/free unused glocks.
- Public lifecycle:
  - `gfs2_glock_get()` finds or creates a glock and initializes state, LVB, address space, work items, stats, and hash insertion.
  - `gfs2_glock_hold()`, `gfs2_glock_put()`, and `gfs2_glock_put_async()` manage references.
  - `gfs2_glock_free()` and `gfs2_glock_free_later()` remove/defer disposal.
- Holder lifecycle and acquisition:
  - `__gfs2_holder_init()`, `gfs2_holder_reinit()`, `gfs2_holder_uninit()`.
  - `gfs2_glock_nq()`, `gfs2_glock_wait()`, `gfs2_glock_holder_ready()`, `gfs2_glock_async_wait()`, `gfs2_glock_dq()`, `gfs2_glock_dq_uninit()`, `gfs2_glock_nq_m()`, and `gfs2_glock_dq_m()`.
- State machine:
  - `may_grant()` implements local compatibility.
  - `add_to_queue()` validates recursion and enqueues waiters.
  - `do_promote()` wakes grantable waiters.
  - `request_demote()` records local or remote demotion requests.
  - `run_queue()` decides promotion versus DLM conversion/demotion.
  - `do_xmote()` calls type-specific sync/invalidation callbacks and then the lock-manager `lm_lock()`.
  - `finish_xmote()` applies DLM replies, calls `go_xmote_bh()`, promotes waiters, or retries conversions.
  - `glock_work_func()` handles asynchronous replies and delayed demotions.
- Cluster callbacks:
  - `gfs2_glock_cb()` receives blocking/demotion callbacks.
  - `gfs2_glock_complete()` receives DLM completion status and queues work.
- Iopen delete work:
  - `gfs2_queue_try_to_evict()`, `gfs2_queue_verify_delete()`, `delete_work_func()`, `gfs2_cancel_delete_work()`, and `gfs2_flush_delete_work()`.
- Object and delete-generation helpers:
  - `glock_set_object()`, `glock_clear_object()`, `gfs2_inode_remember_delete()`, and `gfs2_inode_already_deleted()`.
- Debug and teardown:
  - `gfs2_dump_glock()`, glock/glstats/sbstats/glockfd seq operations, `gfs2_create_debugfs_file()`, `gfs2_delete_debugfs_file()`, `gfs2_register_debugfs()`, `gfs2_unregister_debugfs()`.
  - `gfs2_withdraw_glocks()`, `gfs2_glock_thaw()`, and `gfs2_gl_hash_clear()`.

## Control Flow

The normal acquire path is:

1. Caller initializes a holder with a glock, requested state, and flags.
2. `gfs2_glock_nq()` checks withdrawal, sets `gh_error`, locks the glock, and calls `add_to_queue()`.
3. `run_queue()` promotes immediately when local state is compatible or starts `do_xmote()` when a DLM state change is needed.
4. If the request is synchronous, `gfs2_glock_wait()` waits on `HIF_WAIT`.
5. Once granted, `gfs2_glock_holder_ready()` instantiates the object unless `GL_SKIP` is set.

The DLM conversion path is:

1. `do_xmote()` optionally calls `go_sync()` and `go_inval()` from the glock operation table before demotion/unlock.
2. It invokes `lm_lock()` if the lock manager provides it.
3. Completion arrives through `gfs2_glock_complete()` and is processed by `glock_work_func()`.
4. `finish_xmote()` records state, handles canceled/error/try outcomes, invokes `go_xmote_bh()` when needed, clears demote state, and promotes local waiters.

The release path is:

1. `gfs2_glock_dq()` handles cancellation if the holder is the first waiter on an in-flight conversion.
2. `__gfs2_glock_dq()` removes the holder, clears holder flags, handles `GL_NOCACHE`, and queues work if demotion or more queue processing is needed.
3. The holder is later uninitialized to drop its glock reference.

Unmount/cleanup walks the hash, requests unlock demotions, flushes workqueues, waits for `sd_glock_disposal`, then destroys workqueues and the hash resources.

## Dependencies

This file includes the listed `gfs2.h`, `incore.h`, `glock.h`, `glops.h`, and `inode.h`, plus other GFS2 and Linux infrastructure headers. Within this subset:

- `incore.h` provides the glock, holder, superblock, lock stats, and operation table layouts.
- `glock.h` provides public declarations and constants for states/flags.
- `glops.h` provides operation tables and callbacks used on created glocks.
- `inode.h` provides lookup helpers used by iopen delete verification.

It also depends on lock-manager callbacks from `struct lm_lockops` and kernel rhashtable, workqueue, shrinker, seq_file, pid, and file APIs.

## Integration Points

- `file.c` uses this API around all clustered VFS file operations.
- `inode.c` uses it for lookup, create, link, unlink, rename, permission, fiemap, getattr/setattr, and symlink traversal.
- `glops.c` supplies `go_sync`, `go_inval`, `go_instantiate`, `go_held`, `go_dump`, and callback implementations called from this state machine.
- `incore.h` embeds the holder queues, delayed work items, AIL counters, LVB pointer, and object pointer this file mutates.

## Risks

- Reference-count and workqueue handoff bugs are high impact. Several paths manually adjust `gl_lockref.count` while holding the spinlock.
- Queue ordering matters. Multi-lock acquisition sorts by glock number to avoid deadlock, while async rename paths rely on timeout/retry behavior.
- Recursive locking detection is pid-based with special cases for flock and `GL_NOPID`; incorrect flag use can cause deadlocks or false BUGs.
- Demotion during dirty state depends on type-specific `go_sync`/`go_inval` correctness from `glops.c`.
- DLM recovery freeze handling can hold replies in `GLF_HAVE_FROZEN_REPLY`; thawing must be coordinated or requests can stall.
- `gfs2_gl_hash_clear()` waits up to long intervals for disposal. Ref leaks or stuck work will surface as lingering glocks at unmount.

## Test/Build Signals

- Build coverage validates the public API and struct field assumptions across the subset.
- Runtime signals include successful lock acquisition/release under concurrent read/write/rename/flock workloads, clean unmount without lingering glocks, and no stuck waiters in debugfs glock dumps.
- Debugfs files for glocks, glstats, sbstats, and glockfd provide direct observability of states, refs, queues, and holder flags.
- Withdrawal tests and DLM recovery tests are important because error, frozen-reply, and demotion paths differ from the common fast path.
