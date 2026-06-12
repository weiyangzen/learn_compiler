# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/platform_specific/mutex_fuchsia.cpp

## Purpose
This file implements `gwp_asan::Mutex` operations using Fuchsia `sync_mutex_t`.

## Important APIs/Data Structures
It implements `Mutex::lock`, `Mutex::tryLock`, and `Mutex::unlock` by calling `sync_mutex_lock`, `sync_mutex_trylock`, and `sync_mutex_unlock`.

## Control Flow
Each method directly delegates to the Fuchsia sync API. `tryLock()` returns true only when the underlying call returns `ZX_OK`.

## Dependencies
It depends on `gwp_asan/mutex.h` and `<lib/sync/mutex.h>`.

## Integration Points
The generic `Mutex` wrapper in `mutex.h` uses this implementation on Fuchsia for allocator and backtrace locks.

## Risks
Thread-safety annotations are suppressed with `__TA_NO_THREAD_SAFETY_ANALYSIS`. Behavior depends on Fuchsia sync semantics matching the allocator's non-recursive lock expectations.

## Test/Build Signals
Fuchsia builds and mutex unit tests validate basic locking behavior.
