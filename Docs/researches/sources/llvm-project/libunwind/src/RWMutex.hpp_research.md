# Research: sources/llvm-project/libunwind/src/RWMutex.hpp

## Purpose

`RWMutex.hpp` provides libunwind's small platform abstraction for reader/writer locking. It hides differences among no-thread builds, Windows SRW locks, normal pthread rwlocks, and weak pthread linkage while presenting a uniform `RWMutex` class with shared and exclusive locking methods.

## Important APIs/Data Structures

- `class RWMutex`: hidden libunwind synchronization wrapper in namespace `libunwind`.
- Public methods in every configuration: `lock_shared()`, `unlock_shared()`, `lock()`, and `unlock()`, all returning `bool`.
- No-thread implementation: all methods are no-ops that return true.
- Windows implementation: stores `SRWLOCK _lock = SRWLOCK_INIT` and uses shared/exclusive SRW APIs.
- Normal pthread implementation: stores `pthread_rwlock_t _lock = PTHREAD_RWLOCK_INITIALIZER`.
- Weak pthread implementation: declares weak `pthread_create`, `pthread_rwlock_rdlock`, `pthread_rwlock_wrlock`, and `pthread_rwlock_unlock`; locking is skipped when `pthread_create` is absent.

## Control Flow

Preprocessor selection chooses exactly one implementation. `_LIBUNWIND_HAS_NO_THREADS` produces a no-op lock. `_WIN32` produces an SRW lock. Non-weak pthread builds call the pthread rwlock functions directly and return whether they succeeded. Weak pthread builds first check whether `pthread_create` is available; if not, they behave like the no-thread implementation, otherwise they use pthread rwlock calls.

## Dependencies

- Includes `<windows.h>` for `_WIN32`.
- Includes `<pthread.h>` for threaded non-Windows builds.
- Emits a `#pragma comment(lib, "pthread")` when building ELF with `_LIBUNWIND_LINK_PTHREAD_LIB`.
- Requires `_LIBUNWIND_HIDDEN` from libunwind configuration, although this header itself only includes platform headers.
- Uses `LIBUNWIND_USE_WEAK_PTHREAD` and `_LIBUNWIND_HAS_NO_THREADS` configuration macros to select behavior.

## Integration Points

- Used by shared libunwind state that benefits from concurrent readers and exclusive writers, such as caches or global registration lists.
- Allows libunwind to build in minimal environments where thread support is disabled or pthread symbols may not be linked.
- Keeps callers independent of Windows versus pthread locking APIs.
- The boolean return values let higher-level code detect lock acquisition failures without embedding platform checks.

## Risks

- No-thread and weak-pthread-without-`pthread_create` modes provide no actual synchronization; callers must rely on the build/runtime assumption that no concurrent access occurs.
- Weak pthread gating uses `pthread_create` as a proxy for whether locking is needed and available, matching similar runtime libraries but still a subtle contract.
- The wrapper does not provide RAII guards, so callers must manually pair lock and unlock operations.
- The Windows SRW APIs do not report failure, so methods always return true there.
- There is no fairness or recursion abstraction; behavior follows the underlying platform lock.

## Test/Build Signals

- Build matrix should cover no-thread, Windows, normal pthread, and weak pthread configurations.
- Threaded tests should verify concurrent shared locking and exclusive writer exclusion in pthread and Windows builds.
- Weak-pthread tests should cover both unresolved pthread symbols and resolved pthread symbols where possible.
- Static analysis or focused tests should check callers pair lock/unlock paths correctly because this header does not enforce RAII.
