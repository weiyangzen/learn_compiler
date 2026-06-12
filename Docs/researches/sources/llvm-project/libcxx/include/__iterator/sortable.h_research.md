# Research: sources/llvm-project/libcxx/include/__iterator/sortable.h

## Purpose
Defines the C++20 `sortable` concept for ranges sorting algorithms.

## Important APIs/Data Structures
Concept `sortable<Iter, Comp = ranges::less, Proj = identity>` requires `permutable<Iter>` and `indirect_strict_weak_order<Comp, projected<Iter, Proj>>`.

## Control Flow
No runtime flow; concept composition validates that an iterator can be reordered and that projected elements can be ordered by the comparator.

## Dependencies
Uses identity, ranges comparison operations, permutable, projected, and iterator concepts. Observed includes in this header: `__config`, `__functional/identity.h`, `__functional/ranges_operations.h`, `__iterator/concepts.h`, `__iterator/permutable.h`, `__iterator/projected.h`. Feature/availability gates observed: C++20.

## Integration Points
Constrains ranges sort and related ordering algorithms.

## Risks
Comparator/projection constraints must match standard wording to preserve overload participation and diagnostics.

## Test/Build Signals
Compile sortable mutable random-access iterators, custom comparators/projections, non-permutable iterators, non-orderable projected values, and proxy iterator cases.
