# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/platform_specific/mutex_posix.h

## Purpose
This header defines POSIX mutex storage for GWP-ASan's platform-neutral `Mutex`.

## Important APIs/Data Structures
When `__unix__` is defined, `gwp_asan::PlatformMutex` contains a protected `pthread_mutex_t Mu = PTHREAD_MUTEX_INITIALIZER`.

## Control Flow
There is no runtime flow in the header; `mutex_posix.cpp` implements operations.

## Dependencies
It depends on `<pthread.h>`.

## Integration Points
`mutex.h` includes this header and privately inherits `PlatformMutex` into `Mutex`.

## Risks
The `__unix__` guard must match the platform build source selection. Static initialization is important because allocator objects may live in global storage.

## Test/Build Signals
POSIX build success and mutex tests validate this platform selection.
