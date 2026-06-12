# Research: sources/llvm-project/libcxx/test/libcxx/atomics/stdatomic.h.syn/dont_hijack_header.compile.pass.cpp

## Purpose
Ensures libc++ does not replace or empty out the platform/compiler `<stdatomic.h>` header in modes where C++23 redirection is not necessarily active.

## Important APIs/Data Structures
Uses `atomic_int` from `<stdatomic.h>` as a canary that the header provides real atomic declarations.

## Control Flow
Function `f` declares an `atomic_int` and casts it to void. Successful compilation is enough.

## Dependencies
Includes `<stdatomic.h>`, excludes no-thread configurations, and XFAILs GCC before C++23 because GCC-provided `<stdatomic.h>` is not C++ friendly.

## Integration Points
Protects compatibility for users relying on compiler or platform `<stdatomic.h>` before libc++ added the C++23 header behavior.

## Risks
The test does not inspect type identity or operations; it only proves the header is non-empty and includable.

## Test/Build Signals
Compile-only pass, with GCC pre-C++23 XFAIL documenting expected compiler-header incompatibility.
