# Research: sources/llvm-project/compiler-rt/lib/asan/asan_init_version.h

## Purpose
This header defines the versioned ASan ABI mismatch check symbol used to reject incompatible instrumented objects and runtimes at link or load time.

## Important APIs/Data Structures
The key macro is `__asan_version_mismatch_check`, mapped to `__asan_version_mismatch_check_v8` normally and to `_v9` for 32-bit Android. Comments document ABI changes from v1 through v8 and the Android v9 dynamic-shadow transition.

## Control Flow
There is no runtime logic in this header. Compiler-generated or runtime interface declarations refer to `__asan_version_mismatch_check`, which becomes the versioned symbol name at compile time.

## Dependencies
It depends on `sanitizer_platform.h` for word size and Android platform macros.

## Integration Points
`asan_interface_internal.h` declares the function using this macro. `asan_interface.inc` exports the v8 symbol, and Android 32-bit builds expect the v9 name.

## Risks
Forgetting to bump the version after an ABI-breaking metadata or interface change can allow incompatible code to link. Bumping unnecessarily breaks compatibility.

## Test/Build Signals
Build and linker tests should verify that mismatched runtime and instrumentation versions fail. Android 32-bit tests must validate the v9 symbol selection.
