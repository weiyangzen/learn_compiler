# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/mutex.h

## Purpose
This header defines GWP-ASan's small cross-platform mutex wrapper and RAII scoped lock abstraction used by allocator and backtrace synchronization paths.

## Important APIs/Data Structures
`gwp_asan::Mutex` privately inherits the platform-selected `PlatformMutex` and exposes `lock()`, `tryLock()`, and `unlock()`. `gwp_asan::ScopedLock` locks a referenced `Mutex` on construction and unlocks on destruction.

## Control Flow
Runtime behavior is delegated to `platform_specific/mutex_fuchsia.cpp` or `mutex_posix.cpp`. `ScopedLock` provides structured lock/unlock control flow for exception-free code paths.

## Dependencies
It includes both platform-specific mutex headers with IWYU keep pragmas; preprocessor guards in those headers select the active `PlatformMutex`. It has no C++ standard library dependency.

## Integration Points
`GuardedPoolAllocator` uses `Mutex` for pool metadata and backtrace serialization. Tests exercise locking semantics through `mutex_test.cpp`.

## Risks
The wrapper assumes the platform header defines exactly one compatible `PlatformMutex`. Copy operations are deleted to prevent accidental sharing/copying of native mutex state. Deadlocks remain possible if call sites violate allocator lock ordering.

## Test/Build Signals
`tests/mutex_test.cpp` is the direct runtime signal. The allocator tests also indirectly validate mutex behavior under allocation, deallocation, crash reporting, and enable/disable flows.
