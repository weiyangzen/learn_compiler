# Research: sources/llvm-project/compiler-rt/lib/msan/msan_dl.h

## Purpose
Declares MSan dynamic-loader unpoisoning helpers used by dl-related interceptors.

## Important APIs/Data Structures
Declares `UnpoisonDllAddrInfo(void *info)` and, under `SANITIZER_GLIBC`, `UnpoisonDllAddr1ExtraInfo(void **extra_info, int flags)`.

## Control Flow
No implementation flow is present. The declarations indicate that callers pass raw dynamic-loader result pointers after a successful loader API call.

## Dependencies
Includes `msan.h` and sanitizer_common definitions. The glibc-specific declaration is controlled by sanitizer platform macros.

## Integration Points
Used by `msan_interceptors.cpp` for `dladdr` and `dladdr1` interceptors. The implementation in `msan_dl.cpp` depends on the same API shape.

## Risks
Keeping the glibc guard consistent between header, implementation, and interceptor is required to avoid missing declarations or dead code on non-glibc platforms.

## Test/Build Signals
Compile coverage comes from `msan_dl.cpp` and `msan_interceptors.cpp`. Runtime coverage comes from MSan tests that call dynamic loader APIs.
