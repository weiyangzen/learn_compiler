# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_thread_arg_retval.h

## Purpose
This header declares the `ThreadArgRetval` synchronization and bookkeeping utility used to preserve thread argument and return-value pointers for leak checking and interceptor coordination.

## Important APIs/Data Structures
- `ThreadArgRetval::Args`: holds the thread start routine and either the start argument or the completed return value.
- `ThreadArgRetval`: mutex-annotated class with manual `Lock`/`Unlock` plus higher-level `Create`, `Detach`, `Join`, `GetArgs`, `Finish`, and `GetAllPtrsLocked`.
- `Data`: private per-thread record with `Args`, generation number, `detached`, and `done`.

## Control Flow
- Templated `Create`, `Detach`, and `Join` methods wrap user-provided thread-library operations while preserving internal invariants:
  - `Create` keeps the object locked around thread creation so a child cannot race ahead before its handle is recorded.
  - `Detach` locks across the caller-supplied detach function and the internal state transition.
  - `Join` does not keep the lock across the caller-supplied join function to avoid deadlocks, so it uses a generation token instead.
- Manual lock methods are exposed so callers can aggregate pointer collection or other operations under the same mutex.

## Dependencies
- `sanitizer_dense_map.h`, `sanitizer_list.h`, `sanitizer_mutex.h`, and `sanitizer_common.h`.
- Thread-safety annotations via the `SANITIZER_MUTEX` class annotation and annotated lock methods.

## Integration Points
- Designed for sanitizer interceptor layers that wrap thread APIs and later feed leak-checking roots.
- Complements, but intentionally outlives, the shorter-lived thread states tracked by `ThreadRegistry`.

## Risks
- The header documents missing fork and cancellation support, which is significant for tools that care about precise liveness.
- Because it exposes manual locking, callers must respect the lock contract when invoking the `Locked` methods.

## Test/Build Signals
- The detailed comments explain the concurrency strategy and are effectively part of the API contract.
- Thread-safety annotations provide static-analysis signals on Clang builds.
