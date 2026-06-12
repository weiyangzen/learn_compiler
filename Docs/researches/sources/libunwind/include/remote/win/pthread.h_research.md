# Research: sources/libunwind/include/remote/win/pthread.h

## Purpose
Supplies a minimal Windows-only shim for a subset of POSIX pthread declarations needed to compile libunwind in MSVC-based cross-build scenarios.

## Important APIs/Data Structures
- Constants: `PTHREAD_DESTRUCTOR_ITERATIONS`, `PTHREAD_MUTEX_INITIALIZER`, `PTHREAD_ONCE_INIT`.
- Typedefs: `pthread_key_t`, `pthread_mutex_t`, `pthread_mutexattr_t`, `pthread_once_t`, all mapped to `long`.
- Function declarations: `pthread_key_create`, `pthread_mutex_init`, `pthread_mutex_lock`, `pthread_mutex_unlock`, `pthread_once`, `pthread_setspecific`.

## Control Flow
The header contributes declarations only. Real control flow is delegated to whatever shim or compatibility library defines the declared functions during linking.

## Dependencies
- Guarded by `_MSC_VER`; it is intended only for MSVC-targeted builds.
- Includes `<sys/types.h>` from the companion Windows compatibility layer.

## Integration Points
- Initialization and thread-local-state paths in libunwind can compile against pthread-like APIs even when targeting Windows.
- Any code using once-only initialization or per-thread caches depends on these declarations being consistent with the linked implementation.

## Risks
- The file explicitly states it is incomplete and imprecise, so semantic mismatches with real pthread behavior are expected.
- Using `long` placeholders for mutex and once types hides layout and lifetime semantics.
- If no matching implementation is linked, builds pass compilation but fail at link time.

## Test/Build Signals
- Build signal: MSVC cross-compilation succeeds where pthread names are referenced.
- Validation signal: initialization and thread-local cache paths link and execute without deadlocks or missing-symbol failures on Windows remote-only builds.
