# Research: sources/llvm-project/compiler-rt/lib/nsan/tests/CMakeLists.txt

## Purpose
This CMake file defines NSan unit-test build rules.

## Important APIs/Data Structures
It sets `NSAN_UNITTEST_CFLAGS`, `NSAN_UNITTEST_LINK_FLAGS`, `NSAN_UNITTEST_INSTRUMENTED_LINK_FLAGS`, `NSAN_UNITTESTS`, and the custom target `NsanUnitTests`. It calls `generate_compiler_rt_tests` to produce the architecture-specific executable target.

## Control Flow
The file assembles compile and link flags, appends `-fsanitize=numerical` for instrumented unit-test linking, globs NSan headers, declares test sources, and only generates tests when the default target architecture is in `NSAN_SUPPORTED_ARCH`.

## Dependencies
It depends on `CompilerRTCompile`, compiler-rt unit-test and GoogleTest flags, sanitizer test C++ flags/libraries, compiler-rt include and lib directories, and supported architecture configuration.

## Integration Points
The parent NSan build includes this subdirectory when `COMPILER_RT_INCLUDE_TESTS` is enabled. The generated tests compile `NSanUnitTest.cpp`, `nsan_unit_test_main.cpp`, and GoogleTest sources with numerical sanitizer instrumentation.

## Risks
The `file(GLOB NSAN_HEADERS ../*.h)` variable is named differently from the `DEPS ${NSAN_UNIT_TEST_HEADERS}` reference, which suggests a potential typo or reliance on an external variable. Incorrect target-architecture gating can skip tests unexpectedly.

## Test/Build Signals
Primary signal is generation and build of `Nsan-<arch>-Test` under `NsanUnitTests`. Linkage with `-fsanitize=numerical` validates runtime integration enough to execute the unit tests.
