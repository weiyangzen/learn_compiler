# Research: sources/linux/security/landlock/tsync.c

## Purpose
This file implements Landlock cross-thread synchronization for `LANDLOCK_RESTRICT_SELF_TSYNC`. It updates all eligible sibling threads in a process so a new Landlock domain is enforced with all-or-nothing credential commit semantics.

## Important APIs/Data Structures
- `struct tsync_shared_context` holds old/new credentials, no-new-privs propagation state, error state, and completion barriers.
- `struct tsync_work` is the per-task `task_work` payload.
- `struct tsync_works` is a growable array of preallocated work contexts and referenced tasks.
- `landlock_restrict_sibling_threads()` is the exported entry point used by the syscall implementation.

## Control Flow
The caller takes `exec_update_lock` with `down_write_trylock()` and restarts the syscall if another TSYNC is active. It repeatedly counts sibling threads not yet scheduled, grows the work array, enqueues task work with `TWA_SIGNAL`, waits for all scheduled threads to finish credential preparation, and repeats if newly discovered threads may exist. Each sibling prepares or reuses credentials, waits at `ready_to_commit`, then commits or aborts depending on the shared preparation error. The caller releases all waiters, waits for completion, frees references, unlocks, and returns the stored error.

## Dependencies
The implementation relies on task work, completions, atomics, RCU thread iteration, credential APIs, scheduler signal structures, and Landlock credential-copy helpers.

## Integration Points
`sys_landlock_restrict_self()` calls this after preparing the caller's new credentials. Sibling threads copy the Landlock credential state from the tentative new credentials.

## Risks
Deadlock avoidance depends on serializing TSYNC through `exec_update_lock` and using restart behavior. Races with exiting or newly spawned threads are handled by retry loops and cancellation, but this area is concurrency-sensitive. Error paths must preserve the barrier protocol.

## Test/Build Signals
Tests should stress multi-threaded restriction, simultaneous TSYNC syscalls, thread creation during TSYNC, interrupted waits, exiting threads, and memory-allocation failure paths. Build requires task-work and credential APIs.
