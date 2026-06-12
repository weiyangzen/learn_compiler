# Research: sources/gcc/libstdc++-v3/include/parallel/find_selectors.h

## Purpose
This header defines selector functors that plug concrete search semantics into the generic parallel `__find_template` engine. The same parallel search core can therefore implement `find_if`, `adjacent_find`, `mismatch`, and `find_first_of`.

## Important APIs/data structures
- Marker base: `__generic_find_selector`
- `__find_if_selector`
- `__adjacent_find_selector`
- `__mismatch_selector`
- `__find_first_of_selector<_FIterator>`
- Each selector provides:
  - `operator()` for per-position predicate evaluation
  - `_M_sequential_algorithm(...)` for sequential block fallback/search

## Control flow
- `__find_if_selector` applies the predicate to a single dereferenced element.
- `__adjacent_find_selector` compares adjacent elements and adjusts end handling because the search window is one short.
- `__mismatch_selector` negates a binary predicate to detect the first mismatch.
- `__find_first_of_selector` scans the candidate set linearly for each position.

## Dependencies
- `parallel/tags.h`
- `parallel/basic_iterator.h`
- `<bits/stl_pair.h>`

## Integration points
- `find.h` delegates all per-element logic and sequential-subrange fallback to these selectors.
- The selectors let `find.h` stay algorithm-focused while higher-level algorithm wrappers choose semantics.

## Risks
- `__find_first_of_selector` performs a nested scan over the candidate range for every probed position, so it can be expensive for large candidate sets.
- Correctness depends on the sequential fallback functions matching the exact semantics of the per-position selector.

## Test/build signals
- Compilation signal comes from template instantiation through `find.h`.
- Behavioral validation should come from algorithm-level tests for `find_if`, `adjacent_find`, `mismatch`, and `find_first_of`.
