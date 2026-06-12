# Research: sources/llvm-project/compiler-rt/lib/scudo/standalone/tsd_exclusive.h

## Purpose
Implements the exclusive Scudo TSD registry, where each initialized thread normally uses its own thread-local TSD and falls back to a global TSD in special states.

## Important APIs/Data Structures
`ThreadState`, `TSDRegistryExT`, nested `ScopedTSD`, static thread-local `ThreadTSD` and `State`, and `teardownThread` are the important structures and functions.

## Control Flow
Global `init` initializes the allocator, pthread key, and fallback TSD once. `initThreadMaybe` sets a pthread-specific value, initializes the thread-local TSD, and calls the allocator post-init callback. `ScopedTSD` returns the thread TSD when initialized and enabled, or locks the fallback. TLS destructor delays commit-back until late destructor iterations.

## Dependencies
Depends on `tsd.h`, pthread TLS, Scudo string/stat helpers, allocator registry hooks, and `Option` values.

## Integration Points
Used by Scudo configurations favoring per-thread caches. `disable`/`enable` forces all paths through the locked fallback for allocator-global operations.

## Risks
There is no way to iterate all thread-local TSDs, so stats and cache drains are incomplete for other threads. Minimal init deliberately leaves the thread TSD untouched. Correctness relies on pthread destructor reinsertion succeeding until late teardown.

## Test/Build Signals
Build signal is template instantiation by allocator config. Runtime signals include pthread key creation/deletion, fallback behavior under disable, and thread cache commit on destructor path.
