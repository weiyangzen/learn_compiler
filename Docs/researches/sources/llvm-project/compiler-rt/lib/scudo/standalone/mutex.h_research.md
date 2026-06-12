# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/mutex.h

## Purpose
`mutex.h` declares Scudo’s small platform-backed mutex and RAII lock wrapper.

## Important APIs/data structures
`HybridMutex` exposes `tryLock`, `lock`, `unlock`, and `assertHeld`. It stores an `atomic_u32` on Linux or `sync_mutex_t` on Fuchsia. `ScopedLock` locks a `HybridMutex` in its constructor and unlocks in its destructor.

## Control flow
`lock` first calls `tryLock`, then performs a bounded spin using `delayLoop`, then calls platform `lockSlow`. `unlock` and `tryLock` are defined in platform files. `assertHeld` only performs runtime checking in debug builds.

## Dependencies
It includes `atomic_helpers.h`, `common.h`, `thread_annotations.h`, and Fuchsia sync mutex headers when applicable.

## Integration points
Primary allocator metadata, memory-map coordination, condition variables, ring-buffer initialization, stats, quarantine, and disable/enable paths all use `HybridMutex`.

## Risks
Lock ordering is enforced by callers, not this class. The spin count is a heuristic. `assertHeld` may not verify ownership, only held state, so it cannot detect every misuse.

## Test/build signals
Linux and Fuchsia platform builds validate storage and method definitions. Contention tests and allocator stress tests exercise spin and slow paths.
