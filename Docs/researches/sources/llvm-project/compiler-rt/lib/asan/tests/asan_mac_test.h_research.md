# Research: sources/llvm-project/compiler-rt/lib/asan/tests/asan_mac_test.h

## Purpose
This header declares the C-linkage helper functions implemented in the Apple Objective-C++ ASan test helper file and consumed by `asan_mac_test.cpp`.

## Important APIs/Data Structures
The `extern "C"` declarations cover CoreFoundation allocator double-free helpers, GCD tests, thread-specific-data cleanup, Objective-C object out-of-bounds access, NSURL deallocation, and cross-thread CF memory transfer helpers.

## Control Flow
The header itself has no execution flow. It provides ABI-stable names so C++ GTest code can call Objective-C++/block implementations without C++ name mangling mismatches.

## Dependencies
It depends on being included from C++ and compiled together with `asan_mac_test_helpers.mm`. The declarations assume Apple frameworks are available at link time.

## Integration Points
`asan_mac_test.cpp` includes this file, and CMake includes both source files in Apple instrumented ASan tests.

## Risks
Declaration/definition drift will produce link or ABI failures. The header also declares `TestGCDInTSDDestructor` and `TestPassCFMemoryToAnotherThread`; any missing implementation must be caught by platform builds.

## Test/Build Signals
Successful Apple ASan unit-test linking is the main signal that declarations match helper definitions.
