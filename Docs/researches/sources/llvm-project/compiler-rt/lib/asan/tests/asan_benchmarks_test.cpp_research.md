# Research: sources/llvm-project/compiler-rt/lib/asan/tests/asan_benchmarks_test.cpp

## Purpose
This file contains lightweight ASan benchmark-style tests for memory access overhead, redzone-border access checks, and fake-stack stack-use-after-return overhead. It is built under the `AsanBenchmarks` target rather than the main unit-test target.

## Important APIs/Data Structures
The benchmark helpers are `ManyAccessFunc<T>()`, `BorderAccessFunc()`, and `FunctionWithLargeStack()`. Tests are `ManyAccessBenchmark`, `BorderAccessBenchmark`, and `FakeStackBenchmark`. It includes `asan_test_utils.h` for GTest and sanitizer test utilities.

## Control Flow
`ManyAccessBenchmark` allocates arrays and repeatedly touches many elements for a few primitive types. `BorderAccessBenchmark` repeatedly accesses bytes near allocation boundaries without crossing them. `FakeStackBenchmark` calls a function with a large stack object many times. The custom `main` initializes GTest and runs all tests.

## Dependencies
The file depends on GTest, C/C++ allocation and array behavior, ASan instrumentation from the benchmark build flags, and the helper macros provided by `asan_test_utils.h`.

## Integration Points
It is listed in `ASAN_BENCHMARKS_SOURCES` in the ASan tests CMake file and compiles with `ASAN_UNITTEST_INSTRUMENTED_CFLAGS`.

## Risks
The benchmarks are correctness-shaped GTest cases, not stable performance measurements. Compiler optimization can erase work unless volatile or observable accesses remain sufficient. Timing is not measured here, so regressions require external benchmarking harnesses.

## Test/Build Signals
Successful build of `AsanBenchmarks` and passing execution of the three benchmark tests indicate the file still compiles and runs under ASan instrumentation.
