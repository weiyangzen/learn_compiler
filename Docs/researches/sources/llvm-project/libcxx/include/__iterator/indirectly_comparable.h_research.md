# Research: sources/llvm-project/libcxx/include/__iterator/indirectly_comparable.h

## Purpose
Defines the C++20 `indirectly_comparable` concept for projected iterator comparisons.

## Important APIs/Data Structures
Concept `indirectly_comparable<I1, I2, R, P1, P2>` composes `indirect_binary_predicate` over `projected` iterator types.

## Control Flow
No runtime flow; constraint evaluation checks that the relation can be applied to projected references from both iterator types.

## Dependencies
Uses `__functional/identity`, iterator concepts, and `projected`. Observed includes in this header: `__config`, `__functional/identity.h`, `__iterator/concepts.h`, `__iterator/projected.h`. Feature/availability gates observed: C++20.

## Integration Points
Used by ranges algorithms such as find/search/mismatch/equal variants that compare elements through projections.

## Risks
Projection composition is overload-resolution sensitive; wrong defaults or predicate concept can reject valid algorithms or accept invalid calls.

## Test/Build Signals
Compile constrained algorithm calls with custom projections, heterogeneous iterators, non-comparable projected values, and custom predicates.
