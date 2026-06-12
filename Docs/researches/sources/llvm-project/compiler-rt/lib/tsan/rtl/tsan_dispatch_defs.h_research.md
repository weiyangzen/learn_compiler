# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_dispatch_defs.h

## Purpose
Declares minimal libdispatch/GCD types and constants needed by TSan interceptors without including platform dispatch headers.

## Important APIs/Data Structures
Defines dispatch object pointer types, block/function callback types, scalar typedefs, destructor constants, `DISPATCH_DECL`, and declarations for context/retain/release helpers.

## Control Flow
There is no control flow; the header provides ABI-compatible declarations and weakly avoids real dispatch headers.

## Dependencies
Depends on sanitizer internal integer types and Blocks syntax support.

## Integration Points
Consumed by `tsan_interceptors_libdispatch.cpp` to type intercepted GCD APIs.

## Risks
ABI drift in libdispatch types or scalar widths would break interceptors. The local `size_t`, `off_t`, and related typedefs must match target ABI expectations.

## Test/Build Signals
Build signal is successful Objective-C/Blocks-capable compilation of libdispatch interceptors on supported platforms.
