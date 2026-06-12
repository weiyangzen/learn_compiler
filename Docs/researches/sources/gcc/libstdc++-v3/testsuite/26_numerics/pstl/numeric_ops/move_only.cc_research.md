# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/pstl/numeric_ops/move_only.cc

## Purpose
- This file is a libstdc++ testsuite case for PSTL numeric algorithms. It checks numeric PSTL algorithms with move-only element or accumulator types.

## Important APIs/Data Structures
- Primary headers under test: <numeric>, <execution>.
- Key standard-library symbols exercised: std::reduce, std::execution, std::plus, std::exclusive_scan.
- Testsuite helper dependencies: <testsuite_hooks.h>.
- Local support types used to probe the API surface: Mint.

## Control Flow
- The file is structurally simple and mostly exercises declarations at translation-unit scope; compilation or execution success is the primary control-flow signal.

## Dependencies
- Direct includes: <numeric>, <execution>, <testsuite_hooks.h>.
- DejaGNU directives: // { dg-options "-ltbb" }, // { dg-do run { target c++17 } }, // { dg-require-effective-target tbb_backend }.

## Integration Points
- Uses `testsuite_hooks.h` and the `VERIFY` macro, so pass/fail integrates with the normal libstdc++ runtime harness.
- Hooks into the PSTL/oneTBB-backed test framework imported from LLVM, so execution-policy coverage depends on that backend and helper framework being available.

## Risks
- Backend-dependent tests can fail for environment reasons such as missing TBB/OpenMP support even when the library logic is correct.

## Test/Build Signals
- Primary DejaGNU mode: `run`.
- Directive summary: // { dg-options "-ltbb" }, // { dg-do run { target c++17 } }, // { dg-require-effective-target tbb_backend }.
- Assertion surface: `7` VERIFY calls, `0` static assertions, `0` EXPECT-style checks, `0` expected diagnostic markers.
- Named functions present: Mint, test_reduce, test_transform_reduce, test_exclusive_scan, test_inclusive_scan, test_transform_exclusive_scan, test_transform_inclusive_scan, main.
