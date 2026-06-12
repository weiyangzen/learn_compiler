# Research: sources/llvm-project/libcxx/include/__utility/lazy_synth_three_way_comparator.h

## Purpose
Synthesizes a three-way-like comparison result lazily from a binary comparator, with optimized eager paths for known less/greater comparators.

## Important APIs/Data Structures
`__lazy_compare_result`, `__eager_compare_result`, and `__lazy_synth_three_way_comparator<Comparator, LHS, RHS>` expose result objects with `__less()` and `__greater()` methods.

## Control Flow
Default path stores comparator and operands, evaluating `comp(lhs,rhs)` or `comp(rhs,lhs)` only when queried and asserting strict weak ordering. Specialized paths use `__default_three_way_comparator` once and store an integer result.

## Dependencies
Uses comparator desugaring traits, `default_three_way_comparator`, logical trait combinators, and assertions.

## Integration Points
Used by sorting/heap/algorithm internals that can avoid duplicate comparisons or exploit native three-way comparison.

## Risks
Comparator must model strict weak ordering. Lazy result stores references, so operand/comparator lifetimes must exceed result use.

## Test/Build Signals
Runtime tests should verify lazy call counts, less/greater outcomes, strict-weak-ordering assertions, and eager optimization for standard less/greater comparators.
