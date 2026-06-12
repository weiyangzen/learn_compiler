# Research: sources/gcc/libstdc++-v3/include/parallel/search.h

## Purpose
This header provides the parallel backend for `std::search` and `std::search_n`, using a Knuth-Morris-Pratt-style border table plus OpenMP partitioning of the haystack.

## Important APIs/Data Structures
- `__calc_borders(...)`: computes the failure-function offsets for the pattern.
- `__search_template(...)`: generic parallel search over two random-access sequences with a custom predicate.
- Uses a stack-allocated `__advances` array, a shared `__result` index, an OpenMP lock, and a splitter array.

## Control Flow
1. `__search_template` computes pattern and searchable input lengths.
2. It handles trivial cases: empty pattern or pattern longer than input.
3. The pattern failure table is built by `__calc_borders`.
4. Threads split the searchable prefix with `__equally_split`.
5. Each thread runs a KMP-like scan over its assigned start positions.
6. When a thread finds a match, it updates the global minimum result under a lock.
7. Threads periodically check the shared best result and stop when their local start positions can no longer improve it.

## Dependencies
- `<bits/stl_algobase.h>`.
- `parallel/parallel.h` and `parallel/equally_split.h`.
- OpenMP locks and flush directives for coordination.

## Integration Points
- Serves as a reusable internal template for both `search` and `search_n` wrappers elsewhere in the library.
- Depends on caller-provided predicates, allowing exact equality or generalized matching.

## Risks
- The file assumes random-access iterator arithmetic throughout.
- The variable-length array `__advances[__pattern_length]` is a compiler extension in C++, not standard portable syntax.
- Performance depends on pattern size and the usefulness of early termination from the shared result.

## Test/Build Signals
- OpenMP is required for the parallel search path.
- Lock-based synchronization is the main correctness signal for first-match semantics.
- Tests should include empty pattern handling, overlapping matches, no-match cases, and patterns that straddle splitter boundaries.
