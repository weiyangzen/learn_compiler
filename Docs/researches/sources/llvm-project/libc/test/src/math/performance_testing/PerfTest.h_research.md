# Research: sources/llvm-project/libc/test/src/math/performance_testing/PerfTest.h

## Purpose
`PerfTest.h` defines the shared performance-testing harness used by the math performance binaries. It times two unary or binary functions over representative floating-point bit ranges and emits comparable runtime/throughput data to a log stream.

## Important APIs/Data Structures
- `LIBC_NAMESPACE::testing::PerfTest<OutputType, InputType>` is the template wrapper around the timing loop.
- `FPBits`, `StorageType`, and `U_INT_MAX` provide typed access to floating-point encodings and sampling bounds.
- `BinaryFuncPtr` and `UnaryFuncPtr` define the function-pointer signatures accepted by the macros.
- `run_perf_in_range<binary>` performs the timed loop over one bit interval.
- `run_perf<binary>` orchestrates denormal, normal, and close-exponent ranges.
- `BINARY_INPUT_SINGLE_OUTPUT_PERF*` and `SINGLE_INPUT_SINGLE_OUTPUT_PERF*` macros adapt concrete functions into the harness and return from `main`.

## Control Flow
- `run_perf` opens an output stream and calls `run_perf_in_range` three times for denormal inputs, the full normal range, and values with nearby exponents.
- `run_perf_in_range` builds a lambda that converts sampled storage values into inputs, runs each function for the requested rounds, and uses `Timer` around each run.
- After each timed function run, the harness writes total nanoseconds, average nanoseconds per operation, operations per second, and the A/B average ratio.
- For binary functions, the first operand walks upward while the second walks downward across the same interval.

## Dependencies
- Direct includes: `src/__support/CPP/algorithm.h`, `src/__support/FPUtil/FPBits.h`, `src/__support/macros/config.h`, `test/src/math/performance_testing/Timer.h`, `cstddef`, `fstream`.
- Depends on LLVM libc `cpp::min`, `cpp::numeric_limits`, `FPBits`, and the local `Timer` class.
- Uses `<fstream>` for log output and `<cstddef>` for size/count types.

## Integration Points
- Included by every listed `performance_testing/*_perf.cpp` benchmark source.
- Built as the `.perf_test` header library in `performance_testing/CMakeLists.txt`.
- Links indirectly with `libc_diff_test_utils`, which provides the `Timer` implementation.

## Risks
- The elapsed time includes conversions from bit patterns to floating-point values, so very cheap functions may be affected by harness overhead.
- For small ranges the sample count is capped, but for larger types the fixed sample count is not exhaustive.
- The `volatile` result prevents obvious dead-code elimination but does not isolate all compiler, CPU frequency, or denormal-mode effects.
- The macros return from `main`, so code after a macro invocation is generally unreachable except for syntactic fallthrough after expansion.

## Test/Build Signals
- Build signal: `perf_test` must compile as a header library and benchmark binaries must link against `libc_diff_test_utils`.
- Runtime signal: benchmark logs contain three range sections and A/B throughput ratios.
- No benchmark was run for this research item; observations are from static inspection of the listed source file only.
