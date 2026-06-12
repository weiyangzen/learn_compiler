# Research: sources/gcc/libstdc++-v3/testsuite/25_algorithms/pstl/alg_merge/merge.cc

## Purpose
This file validates the Parallel STL implementation path for the algorithm family under standard execution policies rather than only the classic serial overloads. The main operations under test are merge, is_sorted, includes.

## Important APIs/Data Structures
Algorithm entry points exercised: merge, is_sorted, includes. Local test entry points/helpers: test_merge_by_type. Important local types or aliases: test_merge, test_non_const, namespace TestUtils. `pstl/test_utils.h` supplies `Sequence`, `invoke_on_all_policies`, and `EXPECT_*` helpers that compare serial baselines with policy-driven PSTL execution.

## Control Flow
The test builds input and output sequences, invokes the same algorithm under multiple execution policies, and compares return iterators plus output contents against serial reference behavior or algorithm-specific invariants.

## Dependencies
Direct headers: `pstl/pstl_test_config.h`, `<algorithm>`, `<functional>`, `pstl/execution`, `pstl/algorithm`, `<execution>`, `<algorithm>`, `<functional>`, `pstl/test_utils.h`. PSTL cases depend on `<execution>` plus the backend target requested by DejaGnu, so they validate execution-policy infrastructure as well as algorithm semantics. Comparator coverage depends on `<functional>` for `std::less` or equivalent ordering hooks.

## Integration Points
The file integrates imported LLVM PSTL-style tests with libstdc++ by compiling them against this tree’s `<execution>` and algorithm headers under DejaGnu target gating.

## Risks
PSTL failures can originate in backend availability, execution-policy dispatch, or iterator-category detection rather than the algorithm core itself.

## Test/Build Signals
DejaGnu directives: `dg-options "-ltbb"`; `dg-do run { target c++17 }`; `dg-timeout-factor 3`; `dg-require-effective-target tbb_backend`. PSTL harness signal: 10 `EXPECT_*` assertions compare outputs, return iterators, or invariants against the reference behavior. The file links against TBB and requires the PSTL backend target, so build and execution depend on that environment being available.
