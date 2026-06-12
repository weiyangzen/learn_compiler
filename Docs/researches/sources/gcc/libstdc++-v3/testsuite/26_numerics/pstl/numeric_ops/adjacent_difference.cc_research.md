# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/pstl/numeric_ops/adjacent_difference.cc

## Purpose
- This file is a libstdc++ testsuite case for PSTL numeric algorithms. It acts as a focused regression or conformance slice for this facility.

## Important APIs/Data Structures
- Primary headers under test: <iterator>, <execution>, <algorithm>.
- Key standard-library symbols exercised: std::enable_if, std::is_floating_point, std::iterator_traits, std::next, std::random_access_iterator_tag, std::minus, std::size_t, std::cout, std::endl.
- Testsuite helper dependencies: "pstl/pstl_test_config.h", "pstl/execution", "pstl/algorithm", "pstl/numeric", "pstl/test_utils.h".
- Local support types used to probe the API surface: wrapper, test_one_policy.

## Control Flow
- The runtime path is linear: `main` dispatches test, and those helpers perform the assertions. The observable signal comes from 0 `VERIFY` checks, 0 `static_assert`s, and 4 `EXPECT_*` checks.

## Dependencies
- Direct includes: "pstl/pstl_test_config.h", <iterator>, "pstl/execution", "pstl/algorithm", "pstl/numeric", <execution>, <algorithm>, "pstl/test_utils.h".
- DejaGNU directives: // { dg-options "-ltbb" }, // { dg-do run { target c++17 } }, // { dg-timeout-factor 3 }, // { dg-require-effective-target tbb_backend }.
- Compile-time macro gates visible in the file: PSTL_STANDALONE_TESTS, _PSTL_ICC_17_VC141_TEST_SIMD_LAMBDA_DEBUG_32_BROKEN.

## Integration Points
- Hooks into the PSTL/oneTBB-backed test framework imported from LLVM, so execution-policy coverage depends on that backend and helper framework being available.

## Risks
- Backend-dependent tests can fail for environment reasons such as missing TBB/OpenMP support even when the library logic is correct.

## Test/Build Signals
- Primary DejaGNU mode: `run`.
- Directive summary: // { dg-options "-ltbb" }, // { dg-do run { target c++17 } }, // { dg-timeout-factor 3 }, // { dg-require-effective-target tbb_backend }.
- Assertion surface: `0` VERIFY calls, `0` static assertions, `4` EXPECT-style checks, `0` expected diagnostic markers.
- Named functions present: wrapper, compare, compute_and_check, defined, operator, test, main.
