# Research: sources/llvm-project/libcxx/test/std/algorithms/alg.modifying.operations/alg.copy/pstl.copy_n.pass.cpp

## Purpose
Exercises execution-policy PSTL overloads of copy_n` for libc++ conformance.

## Important APIs/Data Structures
- Primary API under test: execution-policy overload of `copy_n`.
- Headers and support files: <algorithm>, <vector>, "test_macros.h", "test_execution_policies.h", "test_iterators.h", "type_algorithms.h".
- Local helper/data structures detected: TestInt, TestIteratorsInt, CopiedToTester, TestNonTrivial, TestIteratorsNonTrivial.
- Uses execution-policy test helpers and SFINAE macros to verify policy overload participation and return types.

## Control Flow
- `main` invokes test helpers over iterator category lists or policy lists, then runtime `assert` statements validate output values, returned iterators, and side effects.
- PSTL tests iterate over standard execution policies and forward iterator wrappers, usually for vector sizes 0, 1, 2, 100, and 350, checking both trivial and non-trivial element paths.

## Dependencies
- Depends on standard library headers and libc++ test support headers listed above, plus the lit standard-mode gates in the directives.

## Integration Points
- Contributes to libc++ modifying-algorithm conformance coverage under the `test/std/algorithms` tree.
- Interacts with shared test utilities such as iterator wrappers, proxy iterators, type-list iteration, execution policy fixtures, and constexpr macros.

## Risks
- Algorithm regressions can hide in optimized paths for contiguous iterators, packed bits, proxy references, sentinels, result aliases, or execution-policy overload selection.
- PSTL tests rely on feature gating; incomplete-PSTL configurations must skip instead of producing false failures.

## Test/Build Signals
- Observed lit directives: UNSUPPORTED: c++03, c++11, c++14 | REQUIRES: with-pstl.
- Runtime `assert` success is the main test signal; compile-time `static_assert` lines are an additional constexpr/build signal when present.
