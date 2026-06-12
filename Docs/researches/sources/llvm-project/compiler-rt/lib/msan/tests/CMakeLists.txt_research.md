# Research: sources/llvm-project/compiler-rt/lib/msan/tests/CMakeLists.txt

## Purpose
Defines the CMake build for MSan unit tests, including instrumented libc++ setup, test object compilation, loadable shared library construction, and per-architecture/per-mode test executables.

## Important APIs/Data Structures
Important variables include `MSAN_LIBCXX_CFLAGS`, `MSAN_UNITTEST_SOURCES`, `MSAN_LOADABLE_SOURCE`, `MSAN_UNITTEST_HEADERS`, `MSAN_UNITTEST_COMMON_CFLAGS`, `MSAN_UNITTEST_INSTRUMENTED_CFLAGS`, and `MSAN_UNITTEST_LINK_FLAGS`. Macros `msan_compile`, `msan_link_shared`, and `add_msan_tests_for_arch` orchestrate compilation/linking.

## Control Flow
The script configures include paths and flags, removes unused `-stdlib=`, declares `MsanUnitTests`, and for each supported arch with executable tests and libc++/libc++abi paths, builds an instrumented libc++, compiles instrumented gtest and tests, builds `libmsan_loadable`, and creates normal plus instrumentation-with-call-threshold test variants.

## Dependencies
Depends on compiler-rt CMake helpers, gtest, MSan runtime, instrumented libc++/libc++abi sources, sanitizer unwinder libraries, optional `-ldl`, and the installed `msan_ignorelist.txt` resource.

## Integration Points
Connects runtime tests to the `msan` build target and to an instrumented C++ standard library. The loadable module source `msan_loadable.cpp` is compiled as PIC and linked as a shared object for dlopen-style tests.

## Risks
Tests only build when instrumented libc++ paths are available. The build is sensitive to sanitizer flags such as `-fno-sanitize-memory-param-retval` and `-mllvm -msan-keep-going=1`. Shared-library link flags must match target architecture flags.

## Test/Build Signals
Primary signals are `Msan-${arch}-Test` and `Msan-${arch}-with-call-Test` under `MsanUnitTests`. Successful instrumented libc++ construction is a prerequisite signal.
