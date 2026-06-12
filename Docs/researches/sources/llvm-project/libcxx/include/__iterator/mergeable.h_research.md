# Research: sources/llvm-project/libcxx/include/__iterator/mergeable.h

## Purpose
Defines the C++20 `mergeable` concept for merge algorithms.

## Important APIs/Data Structures
Concept `mergeable<I1, I2, Out, R, P1, P2>` composes input iterators, weakly incrementable output, indirectly copyable inputs to output, and indirect strict weak ordering over projections.

## Control Flow
No runtime flow; constraint composition checks that two projected input ranges can be ordered and copied to the output iterator.

## Dependencies
Uses functional identity/ranges operations, iterator concepts, indirectly_copyable, and projected. Observed includes in this header: `__config`, `__functional/identity.h`, `__functional/ranges_operations.h`, `__iterator/concepts.h`, `__iterator/projected.h`. Feature/availability gates observed: C++20.

## Integration Points
Used by ranges merge/set algorithms to constrain overloads before instantiation.

## Risks
Too strict constraints reject valid output/projection combinations; too loose constraints defer errors into algorithm bodies.

## Test/Build Signals
Compile merge-like calls with heterogeneous inputs, custom comparator/projections, move-only output iterators, non-copyable inputs, and non-orderable projections.
