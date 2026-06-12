# Research: sources/linux/fs/gfs2/glock.h

## Purpose

`glock.h` declares the public interface and constants for the GFS2 glock layer. A glock is GFS2's clustered lock abstraction: it wraps DLM lock state, local holder queues, demotion rules, object attachment, and debug/cleanup operations. This header is the contract used by `file.c`, `inode.c`, `glops.c`, and `glock.c`.

The file defines lock types, lock states, lock request flags, DLM reply flags, lock timing constants, the lock-module operation table, helper structs, public glock APIs, and small inline helpers.

## Important APIs/Data Structures

- Lock types: `LM_TYPE_INODE`, `LM_TYPE_RGRP`, `LM_TYPE_META`, `LM_TYPE_IOPEN`, `LM_TYPE_FLOCK`, `LM_TYPE_QUOTA`, `LM_TYPE_JOURNAL`, and related constants identify a glock namespace. `glops.c` maps these types to `gfs2_glock_operations`.
- Lock states: `LM_ST_UNLOCKED`, `LM_ST_EXCLUSIVE`, `LM_ST_DEFERRED`, and `LM_ST_SHARED`. Compatibility is documented in the header: shared locks share with shared, deferred shares with deferred, and exclusive is normally solitary.
- Request flags: `LM_FLAG_TRY`, `LM_FLAG_TRY_1CB`, `LM_FLAG_RECOVER`, `LM_FLAG_ANY`, `LM_FLAG_NODE_SCOPE`, plus local GFS2 flags such as `GL_ASYNC`, `GL_EXACT`, `GL_SKIP`, `GL_NOPID`, `GL_NOCACHE`, and `GL_NOBLOCK`.
- DLM output flags: `LM_OUT_ST_MASK`, `LM_OUT_TRY_AGAIN`, `LM_OUT_DEADLOCK`, `LM_OUT_CANCELED`, and `LM_OUT_ERROR` describe lock-manager completion status.
- `struct lm_lockops`: lock-manager backend callbacks, including mount/unmount, lock, cancel, recovery notification, withdraw, and lock release.
- `struct gfs2_glock_aspace`: embeds a `struct gfs2_glock` with a metadata `address_space` for glock types that have `GLOF_ASPACE`.
- Public lifecycle APIs: `gfs2_glock_get()`, `gfs2_glock_hold()`, `gfs2_glock_put()`, `gfs2_glock_put_async()`, holder init/reinit/uninit helpers, `gfs2_glock_nq()`, `gfs2_glock_wait()`, `gfs2_glock_dq()`, `gfs2_glock_nq_m()`, `gfs2_glock_dq_m()`, and number-based acquisition through `gfs2_glock_nq_num()`.
- Debug and maintenance APIs: `gfs2_dump_glock()`, `gfs2_print_dbg()`, `gfs2_gl_hash_clear()`, `gfs2_withdraw_glocks()`, debugfs registration, and delete-work helpers.
- Inline helpers: `gfs2_glock_is_locked_by_me()`, `gfs2_glock2aspace()`, `gfs2_glock_nq_init()`, `gfs2_holder_mark_uninitialized()`, `gfs2_holder_initialized()`, `gfs2_holder_queued()`, and `glock_needs_demote()`.

## Control Flow

The header does not implement the full state machine, but it establishes how callers enter it:

1. Callers initialize a `gfs2_holder` with a target state and flags.
2. They enqueue it with `gfs2_glock_nq()` or use `gfs2_glock_nq_init()` to combine initialization and enqueueing.
3. Successful holders are later released with `gfs2_glock_dq()` or `gfs2_glock_dq_uninit()`.
4. Multi-lock operations initialize several holders and acquire them through `gfs2_glock_nq_m()` or asynchronous waits.
5. Lock-manager callbacks enter through `gfs2_glock_cb()` and `gfs2_glock_complete()`.

The inlines are small but important. `gfs2_glock_is_locked_by_me()` scans the holder queue under `gl_lockref.lock` and is used by inode permission and lookup paths to avoid recursive locking. `gfs2_glock2aspace()` converts glocks with `GLOF_ASPACE` into their attached metadata mapping.

## Dependencies

This header includes Linux scheduler/parser headers and GFS2 `incore.h` and `util.h`. It depends heavily on structures defined in `incore.h`: `struct gfs2_glock`, `struct gfs2_holder`, `struct gfs2_sbd`, `struct gfs2_glock_operations`, and flag definitions such as `HIF_HOLDER`, `GLF_DEMOTE`, and `GLF_PENDING_DEMOTE`.

## Integration Points

- `glock.c` implements the API and the queue/demotion state machine declared here.
- `file.c` uses holder init/enqueue/dequeue around seeks, directory iteration, mmap faults, reads, writes, fallocate, fsync-related flushing, and flock locks.
- `inode.c` uses glocks around inode lookup, create/link/unlink/rename, permission, getattr/setattr, fiemap, symlink reads, and seek operations.
- `glops.c` provides per-type callbacks that `glock.c` invokes during promote/demote/instantiate.
- `incore.h` provides the concrete holder and glock layouts that the inline helpers inspect.

## Risks

- The holder lifecycle is easy to misuse. A holder initialized with `gfs2_holder_init()` owns a glock reference and must be uninitialized exactly once.
- `GL_SKIP` bypasses instantiation checks in `gfs2_glock_holder_ready()`, so callers must only use it when they know the object state is already valid or will be populated separately.
- `LM_FLAG_ANY` can grant compatible but not exact states. Callers that require a specific state must use exact semantics.
- The recursive-lock detection in `glock.c` relies on meaningful owner pids and `GL_NOPID`; misuse can mask or falsely trigger recursion traps.
- Inline queue inspection assumes `gl_holders` ordering conventions maintained by `glock.c`.

## Test/Build Signals

- Build signals include type compatibility between this header and `glock.c`, `file.c`, `inode.c`, and `glops.c`.
- Runtime confidence comes from filesystem operations that exercise shared, deferred, and exclusive glock acquisition: open/read/write, directory lookup, rename, flock, and unmount cleanup.
- Debugfs glock dumps and glock statistics are useful signals for state-machine health because they expose holder flags, glock flags, states, refcounts, and queue counts.
