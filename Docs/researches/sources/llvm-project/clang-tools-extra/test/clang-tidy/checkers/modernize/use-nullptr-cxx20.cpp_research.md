# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/modernize/use-nullptr-cxx20.cpp

## Purpose
This C++20 test ensures `modernize-use-nullptr` does not corrupt rewritten comparison operators involving `<=>` and standard comparison category internals.

## Important APIs/Data Structures
It mocks `std::strong_ordering` and implementation-specific unspecified parameter types for Clang and GCC library styles. Class `A` has a defaulted spaceship operator, and template `P` tests friend defaulted comparison.

## Control Flow
The file runs twice, once with `-DGCC` and once with `-DCLANG`. It verifies ordinary pointer comparisons to zero are changed to `nullptr` while rewritten relational operators and comparison-category comparisons to literal zero are not changed.

## Dependencies
It depends on C++20 comparison rewriting semantics, mocked standard-library comparison-category declarations, and clang-tidy fix verification.

## Integration Points
The test integrates `modernize-use-nullptr` with C++20 rewritten binary operators, defaulted `operator<=>`, and implementation-specific library shapes.

## Risks
The key risk is replacing the synthetic zero-like operand in rewritten comparison-category operators, producing nonsensical expressions such as comparisons against `nullptr`.

## Test/Build Signals
Passing means pointer `0` becomes `nullptr` in real pointer contexts, but `<`, `>=`, `<=>`, and comparison-category zero tests stay intact.
