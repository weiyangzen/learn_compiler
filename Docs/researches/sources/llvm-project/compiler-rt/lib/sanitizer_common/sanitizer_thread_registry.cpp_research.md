# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_thread_registry.cpp

## Purpose
Implements common sanitizer thread bookkeeping. It tracks thread lifecycle state, parentage, user ids, OS ids, names, reuse/quarantine behavior, and live/running/alive counts.

## Important APIs and Data Structures
Implements `ThreadContextBase` state transitions (`SetCreated`, `SetStarted`, `SetFinished`, `SetJoined`, `SetDead`, `Reset`, destroyed flag methods) and `ThreadRegistry` operations (`CreateThread`, `StartThread`, `FinishThread`, `DetachThread`, `JoinThread`, lookup, callbacks, user id consumption, fork handling). Important containers are `threads_`, `dead_threads_`, `invalid_threads_`, and `live_`.

## Control Flow
Creation reuses a context from `invalid_threads_` or allocates a new one, checks limits, records a unique id, and increments alive counts. Starting moves a created thread to running and increments running count. Finishing decrements alive/running counts, marks joinable threads finished or detached/never-started threads dead, then sets the destroyed flag. Joining spins until the destroyed flag is observed, then moves a finished context to dead and quarantine. Quarantine delays reuse of dead contexts, resets them after the quarantine size is exceeded, and optionally retires contexts after `max_reuse_`.

## Dependencies
The file depends on `sanitizer_thread_registry.h`, placement-new support for allocator-backed contexts, sanitizer locking, atomics, intrusive lists, dense maps, reporting, and termination helpers.

## Integration Points
Sanitizer runtimes use this registry as their canonical mapping between sanitizer tids, OS thread ids, user thread handles, and reporting metadata. Tool-specific subclasses override `ThreadContextBase` hooks such as `OnCreated`, `OnStarted`, `OnFinished`, and `OnDead`.

## Risks
Lifecycle invariants are strict and enforced by `CHECK`; incorrect interceptor ordering can terminate the process. `JoinThread` busy-yields until `SetDestroyed`, so missing finish notifications can hang. User id uniqueness is required and duplicate user ids trigger checks. Fork handling only purges user ids for non-current threads, leaving other context data intact by design. Context reuse can obscure stale references if callers hold raw `ThreadContextBase *` too long.

## Test and Build Signals
Tests should cover created-running-finished-dead transitions, detached threads, joinable threads, failed creation finishing from `ThreadStatusCreated`, context quarantine/reuse limits, user id lookup/consume, fork cleanup, and thread naming. Broad sanitizer thread tests exercise this indirectly.
