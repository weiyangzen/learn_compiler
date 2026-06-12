# Research: sources/llvm-project/compiler-rt/lib/gwp_asan/tests/CMakeLists.txt

## Purpose
This CMake file builds the GWP-ASan host unit test binary/targets and links the core runtime plus optional sanitizer-common backtrace, signal handler, options parser, and sanitizer common support.

## Important APIs/Data Structures
Key variables are `GWP_ASAN_UNITTEST_CFLAGS`, `GWP_ASAN_UNITTESTS`, `GWP_ASAN_UNIT_TEST_HEADERS`, `GWP_ASAN_UNITTEST_LINK_FLAGS`, `GWP_ASAN_TEST_RUNTIME`, and `GWP_ASAN_TEST_RUNTIME_OBJECTS`. It creates `GwpAsanUnitTests` and a static `RTGwpAsanTest.<arch>` runtime.

## Control Flow
The file sets test compile/link flags, lists test sources, creates a custom test target, then only generates tests if `COMPILER_RT_DEFAULT_TARGET_ARCH` is in `GWP_ASAN_SUPPORTED_ARCH`. The generated test runtime aggregates object libraries before `generate_compiler_rt_tests` builds the gtest executable.

## Dependencies
Depends on compiler-rt CMake helpers, gtest source/flags, sanitizer test libraries, sanitizer common runtime objects, and host default architecture variables.

## Integration Points
This is the build-system integration point for every GWP-ASan test source in this subset. It links optional components so crash-report, options, and backtrace tests run against the same APIs supporting allocators may use.

## Risks
The source list includes tests not present in this work item (`thread_contention.cpp`, `utilities.cpp`), so local subset reports are not a complete test target inventory. Tests are host-only, not cross-architecture runtime tests.

## Test/Build Signals
Successful configuration creates `GwpAsan-<arch>-Test`. Link failures often indicate missing optional object libraries or sanitizer-common dependency drift.
