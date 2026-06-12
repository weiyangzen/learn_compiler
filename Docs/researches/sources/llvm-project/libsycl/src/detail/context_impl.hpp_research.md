# Research: sources/llvm-project/libsycl/src/detail/context_impl.hpp

## Purpose
Declares internal implementation storage for `sycl::context`.

## Important APIs/Data Structures
Defines `ContextImpl : enable_shared_from_this`, private construction tag, static `create`, `getPlatformImpl`, `iterateDevices`, `getBackend`, and `PlatformImpl &MPlatform`.

## Control Flow
Only controlled callers create shared `ContextImpl` objects; public context wrappers hold shared pointers and call into these methods.

## Dependencies
Direct includes/imports: sycl/__impl/context.hpp, sycl/__impl/detail/config.hpp, OffloadAPI.h, functional. Part of the listed libsycl slice; it integrates through the public headers, CMake targets, or the shown implementation wrappers rather than standalone execution.

## Integration Points
For libsycl, this file connects to neighboring declarations/definitions through the object-wrapper and build-system contracts visible in the listed files.

## Risks
The implementation currently stores only a platform reference, so object lifetime depends on platform implementation stability. Explicit-device contexts are not represented yet.

## Test/Build Signals
Compile/link signal with `context.cpp` and platform implementation users.
