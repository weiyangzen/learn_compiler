# Research: sources/llvm-project/compiler-rt/lib/rtsan/rtsan_interceptors.h

## Purpose
Declares RTSan interceptor initialization for the runtime core.

## Important APIs/Data Structures
Declares `__rtsan::InitializeInterceptors()`.

## Control Flow
No executable flow is present in the header. The implementation registers platform interceptors when called during RTSan initialization.

## Dependencies
This header is self-contained and only opens namespace `__rtsan`.

## Integration Points
`rtsan.cpp` includes this header and calls `InitializeInterceptors()` from `__rtsan_init`. The POSIX implementation lives in `rtsan_interceptors_posix.cpp` behind `SANITIZER_POSIX`.

## Risks
If a platform lacks an implementation for this declaration, the RTSan runtime will fail to link. The API has no return value, so initialization failures are expected to be fatal or handled internally.

## Test/Build Signals
Linking `clang_rt.rtsan` and running interceptor tests validate this declaration-to-definition path.

