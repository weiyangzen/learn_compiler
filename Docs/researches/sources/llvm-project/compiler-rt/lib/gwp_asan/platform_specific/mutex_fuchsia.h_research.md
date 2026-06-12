# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/platform_specific/mutex_fuchsia.h

## Purpose
This header defines the Fuchsia native mutex storage used by GWP-ASan's cross-platform `Mutex`.

## Important APIs/Data Structures
When `__Fuchsia__` is defined, `gwp_asan::PlatformMutex` contains a protected `sync_mutex_t Mu`.

## Control Flow
There is no runtime flow in the header. `mutex_fuchsia.cpp` operates on the stored `Mu`.

## Dependencies
It depends on `<lib/sync/mutex.h>`.

## Integration Points
`mutex.h` privately inherits this platform type into `Mutex`.

## Risks
The preprocessor guard must align with the implementation selection. The native mutex must be valid for constexpr/default initialization.

## Test/Build Signals
Fuchsia compilation and mutex tests validate availability and initialization.
