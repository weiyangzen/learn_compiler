# Research: sources/llvm-project/compiler-rt/lib/asan/tests/CMakeLists.txt

## Purpose
This CMake file defines ASan unit-test and benchmark build rules. It separates uninstrumented runtime tests from integration tests compiled with `-fsanitize=address`, then creates static, dynamic, inline, and instrumentation-call-threshold variants per supported architecture.

## Important APIs/Data Structures
Key lists are `ASAN_UNITTEST_COMMON_CFLAGS`, `ASAN_UNITTEST_COMMON_LINK_FLAGS`, `ASAN_UNITTEST_INSTRUMENTED_CFLAGS`, `ASAN_NOINST_TEST_SOURCES`, `ASAN_INST_TEST_SOURCES`, and `ASAN_BENCHMARKS_SOURCES`. Main targets are `AsanUnitTests`, `AsanDynamicUnitTests`, and `AsanBenchmarks`. The local function `add_asan_tests(arch test_runtime)` wraps `generate_compiler_rt_tests` and `add_compiler_rt_test`.

## Control Flow
The file builds common compile/link flags, adds platform-specific flags, declares source buckets, and defines `add_asan_tests`. For executable test hosts, it filters supported architectures, constructs a runtime object library per architecture, and emits inline and call-instrumented variants. Android uses direct executables instead of the generic generated-test path.

## Dependencies
It depends on compiler-rt CMake helpers, GTest sources, ASan runtime targets, sanitizer common targets, platform libraries such as pthread/dl/rt/log, Darwin weak-symbol helpers, and Foundation on Apple.

## Integration Points
The source lists pull in the ASan test files in this work item. The generated tests feed compiler-rt's lit/CMake test suites and depend on runtime object targets produced elsewhere.

## Risks
Runtime/compiler version skew is explicitly part of the instrumented tests. Platform branches can hide missing link flags. Dynamic-runtime generation differs for MSVC. Android bypasses the usual architecture subdirectory layout.

## Test/Build Signals
Configure should create `AsanUnitTests`, `AsanDynamicUnitTests`, and `AsanBenchmarks`. Build signals include `Asan-<arch>-inline-Test`, `Asan-<arch>-calls-Test`, noinst variants, and dynamic variants where static ASan runtime support is available.
