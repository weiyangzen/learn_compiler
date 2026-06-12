# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/pstl/feature_test-3.cc

## Purpose
Preprocess-time coverage for <execution>: it verifies that `__cpp_lib_parallel_algorithm` and `__cpp_lib_execution` are visible with the expected SD-6 values under the configured target.

## Important APIs/Data Structures
There are no runtime data structures; the only meaningful API surface is the preprocessor macro contract exported by the included standard header. The failing path is `#error`, so the test treats a missing or mismatched macro value as a hard preprocessing failure.

## Control Flow
Control flow is purely preprocess-time: include the header, test the macro guards, and fail immediately with `#error` if a definition is missing or has the wrong value. There is no runtime entry point.

## Dependencies
The dependency surface is intentionally minimal: <execution>. No testsuite helpers are needed because the contract is expressed entirely through preprocessor macros and dg directives.

## Integration Points
The file integrates with libstdc++'s PSTL/TBB test lane rather than the general algorithm harness. Its dg contract is `dg-do preprocess {target c++17; dg-require-effective-target tbb_backend; dg-add-options no_pch`, and successful completion is reported through `done()`/`EXPECT_*` instead of `VERIFY`.

## Risks
These checks only cover macro visibility and numeric values. They say nothing about whether the associated algorithms actually work once the headers are included.

## Test/Build Signals
dg directives: `dg-do preprocess {target c++17; dg-require-effective-target tbb_backend; dg-add-options no_pch`. Failure mode is preprocessing via `#error`, not runtime execution.
