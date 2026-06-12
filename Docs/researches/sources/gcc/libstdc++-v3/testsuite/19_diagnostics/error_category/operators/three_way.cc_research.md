# Research: sources/gcc/libstdc++-v3/testsuite/19_diagnostics/error_category/operators/three_way.cc

## Purpose
Exercises `std::error_category` in a `run (target c++20` libstdc++ testsuite case.

## Important APIs/Data Structures
- Helper routines or named test entry points: `test01`, `test02`.

## Control Flow
- The file organizes its checks around `test01()`, `test02()`.
- `main()` is the harness entry point and runs the helper checks in sequence.
- Runtime observations are enforced with `VERIFY`, which turns the first failed assumption into a test failure.

## Dependencies
- Direct includes: `system_error`, `testsuite_error.h`.
- Testsuite-local headers or companion sources provide assertion macros, fake categories, or auxiliary declarations needed to express the check.
- The library surface under test is `std::error_category`, so the file depends more on header semantics and ABI contracts than on custom project code.

## Integration Points
- The file is wired into GCC's DejaGNU-driven libstdc++ regression suite, so it acts as a narrow executable specification for `std::error_category`.
- Integration with `testsuite_error.h` lets the file validate standard error machinery against reusable fake categories and conditions shared across diagnostics tests.

## Risks
- These diagnostics tests freeze subtle conversion, comparison, hashing, and ADL rules that are easy to regress with seemingly harmless implementation refactors.

## Test/Build Signals
- Primary harness action: `run (target c++20`.
- Relevant DejaGNU directives: `dg-do run { target c++20`.
- Runtime success is signaled by all `VERIFY` checks holding and the process exiting normally.
