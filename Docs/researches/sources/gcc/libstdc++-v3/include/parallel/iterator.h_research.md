# Research: sources/gcc/libstdc++-v3/include/parallel/iterator.h

## Purpose
This header defines lightweight iterator tuple wrappers used to present zipped iterator views to generic parallel backends, primarily for `transform`-like operations.

## Important APIs/data structures
- `_IteratorPair<_Iterator1, _Iterator2, _IteratorCategory>`
- `_IteratorTriple<_Iterator1, _Iterator2, _Iterator3, _IteratorCategory>`
- Supported operations include increment/decrement, offset addition, subtraction, assignment, and conversion to one of the wrapped iterators.

## Control flow
- Both wrappers forward iterator movement to all wrapped iterators.
- Arithmetic operations preserve synchronized offsets between the component iterators.
- Conversion operators expose the output-side iterator (`_Iterator2` for pair, `_Iterator3` for triple).

## Dependencies
- `parallel/basic_iterator.h`
- `<bits/stl_pair.h>`

## Integration points
- `for_each_selectors.h` uses `_IteratorPair` fields `first/second` for unary transform and adjacent-difference selectors.
- `__transform2_selector` uses `_IteratorTriple` fields `_M_first/_M_second/_M_third`.

## Risks
- These are not full STL-conforming iterators; they provide only the operations the parallel layer expects.
- `value_type` is declared as `void`, reflecting adaptor usage rather than general iterator interoperability.
- Missing comparison operators limit general-purpose reuse.

## Test/build signals
- Compile-time integration with transform-related algorithms is the main signal.
- No local assertions or runtime checks are present.
