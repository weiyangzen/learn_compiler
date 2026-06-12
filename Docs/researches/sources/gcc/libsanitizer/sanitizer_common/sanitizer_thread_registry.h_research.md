# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_thread_registry.h

## Purpose
This header defines the generic thread lifecycle model and registry API shared across sanitizer runtimes.

## Important APIs/Data Structures
- `enum ThreadStatus`: `Invalid`, `Created`, `Running`, `Finished`, `Dead`.
- `enum class ThreadType`: `Regular`, `Worker`, `Fiber`.
- `ThreadContextBase`: extensible per-thread state object with common identifiers and lifecycle hooks.
- `ThreadRegistry`: mutex-annotated owner of thread contexts and lifecycle operations.
- `ThreadRegistryLock`: scoped lock alias for the registry mutex.

## Control Flow
- The header establishes the legal lifecycle phases and the operations that move a thread through them:
  - `CreateThread`
  - `StartThread`
  - `FinishThread`
  - `DetachThread`
  - `JoinThread`
- It also exposes query and mutation helpers such as `FindThread`, `FindThreadContextByOsIDLocked`, `SetThreadName`, `ConsumeThreadUserId`, and `OnFork`.
- `ThreadContextBase` hook methods give tool-specific subclasses a place to bind additional state transitions to the shared lifecycle.

## Dependencies
- `sanitizer_common.h`, `sanitizer_dense_map.h`, `sanitizer_list.h`, and `sanitizer_mutex.h`.
- Uses thread-safety annotations through the `SANITIZER_MUTEX` class decoration and annotated lock methods.

## Integration Points
- Used by sanitizer tools that need a reusable, platform-neutral thread registry.
- The subclass hook design lets ThreadSanitizer-, LeakSanitizer-, or other tool-specific contexts piggyback on the same core lifecycle engine.
- `sanitizer_thread_history.h` consumes this API for report generation.

## Risks
- The API exposes both locked and unlocked entry points, so callers must respect the lock discipline documented in comments.
- The registry models both user thread ids and internal tids; confusion between them would cause subtle logic errors.

## Test/Build Signals
- The comments around each method describe concurrency and lifetime expectations clearly, which is important because many behaviors are only apparent at runtime.
- Static thread-safety annotations provide build-time analysis value on Clang.
