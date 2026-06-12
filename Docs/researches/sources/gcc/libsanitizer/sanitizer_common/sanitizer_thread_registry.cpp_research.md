# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_thread_registry.cpp

## Purpose
This file implements the sanitizer runtime’s generic thread bookkeeping engine. It tracks thread lifecycle states, user-visible thread identifiers, parent/creation metadata, naming, quarantine/reuse policy, and post-fork cleanup.

## Important APIs/Data Structures
- `ThreadContextBase`: lifecycle-bearing per-thread record with hooks such as `OnCreated`, `OnStarted`, `OnFinished`, `OnJoined`, `OnDead`, and `OnReset`.
- `ThreadRegistry`: owns all thread contexts and exposes operations like `CreateThread`, `StartThread`, `FinishThread`, `DetachThread`, `JoinThread`, `SetThreadName`, and `OnFork`.
- Internal containers:
  - `threads_`: indexed storage of all allocated contexts.
  - `dead_threads_`: quarantine list for dead threads waiting before reuse.
  - `invalid_threads_`: reusable contexts that have been reset.
  - `live_`: map from user thread ids to internal tids.

## Control Flow
- `CreateThread` first tries to reuse a context from `QuarantinePop`; otherwise it allocates a new one until `max_threads_` is reached, at which point it reports an error and dies.
- Newly created threads get unique monotonically increasing `unique_id` values and optional `parent_tid`/`stack_id` metadata.
- `StartThread` moves a context from `Created` to `Running` and records OS thread id and thread type.
- `FinishThread` decrements alive/running counts, transitions joinable threads to `Finished`, transitions detached or never-started threads directly to `Dead`, and marks `thread_destroyed` so joiners can observe completion.
- `DetachThread` either marks a live thread detached or, if it already finished, erases its `user_id`, marks it dead, and quarantines it immediately.
- `JoinThread` spins until `GetDestroyed()` becomes true, then consumes the join and quarantines the context.
- `QuarantinePush` keeps recently dead contexts in `dead_threads_` until the quarantine size is exceeded, then resets the oldest one, increments `reuse_count`, and moves it to `invalid_threads_` unless `max_reuse_` was reached.
- `OnFork` purges `user_id` mappings for all surviving non-current threads in the child process to avoid collisions with future thread creation.

## Dependencies
- `sanitizer_thread_registry.h` for the public declarations and types.
- `sanitizer_placement_new.h` for allocator-based construction.
- Core synchronization primitives via `ThreadRegistryLock` and the underlying mutex.

## Integration Points
- Serves as a foundational service for multiple sanitizers that need thread lifecycle tracking, reporting, or metadata attachment.
- Works with `sanitizer_thread_history.cpp` through shared fields like `parent_tid`, `stack_id`, and `unique_id`.
- Can be subclassed through `ThreadContextBase` hook methods so tool-specific state follows the same lifecycle transitions.

## Risks
- The join path uses a busy-yield loop waiting on `thread_destroyed`; correctness is simple, but performance depends on prompt teardown notification.
- Reuse of thread contexts is intentionally delayed through quarantine, but incorrect `user_id` handling would lead to hard-to-debug false joins or stale references.
- The main thread is never reused, which simplifies semantics but makes tid `0` special across the system.

## Test/Build Signals
- The code contains many explicit `CHECK` invariants around status transitions, map consistency, and counts, which are strong internal validation signals.
- The `max_threads_`, quarantine, reuse-count, and fork-cleanup paths are distinct behaviors that merit dedicated integration tests.
