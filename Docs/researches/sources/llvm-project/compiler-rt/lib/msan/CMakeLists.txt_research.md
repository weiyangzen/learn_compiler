# Research: sources/llvm-project/compiler-rt/lib/msan/CMakeLists.txt

## Purpose
Defines the MemorySanitizer runtime build: core C/C++ source lists, headers, compiler flags, per-architecture static runtimes, symbol resources, ignorelist resource, and optional tests.

## Important APIs/Data Structures
Important variables include `MSAN_RTL_SOURCES`, `MSAN_RTL_CXX_SOURCES`, `MSAN_RTL_HEADERS`, `MSAN_RTL_CFLAGS`, and `MSAN_RUNTIME_LIBRARIES`. It creates compiler-rt runtimes `clang_rt.msan` and `clang_rt.msan_cxx` for each `MSAN_SUPPORTED_ARCH`.

## Control Flow
The script sets include paths, populates source/header lists, configures sanitizer flags with no RTTI, PIE except FreeBSD, and freestanding where supported. It declares the `msan` component, loops over supported architectures to create the core and C++ runtimes, optionally creates symbol targets, adds the ignorelist resource, and descends into `tests` when test inclusion is enabled.

## Dependencies
Depends on compiler-rt CMake helpers and object libraries for interception, sanitizer_common, coverage, symbolizer, and UBSan. The C++ runtime depends on `msan_new_delete.cpp`.

## Integration Points
This is the build root connecting all MSan runtime implementation files. It also installs `msan_ignorelist.txt` as a resource used by instrumented libc++ and tests.

## Risks
Runtime source/header lists must stay synchronized with implementation files. PIE/freestanding flags are important for shadow-memory assumptions and avoiding unwanted libc calls. Symbol generation depends on `SANITIZER_USE_SYMBOLS`.

## Test/Build Signals
Successful compiler-rt build of `clang_rt.msan-${arch}`, `clang_rt.msan_cxx-${arch}`, and `msan_ignorelist` is the primary signal. Optional test coverage is enabled by `COMPILER_RT_INCLUDE_TESTS`.
