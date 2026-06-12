# Research: sources/llvm-project/libc/src/__support/CPP/iterator.h

## Purpose
Provides minimal iterator tags, pointer traits, reverse iteration, and distance helpers.

## Important APIs/Data Structures
Defines `input_iterator_tag`, `random_access_iterator_tag`, `iterator_traits<T *>`, `reverse_iterator<Iter>`, and `distance`.

## Control Flow
`reverse_iterator` stores a base iterator and adjusts dereference/indexing around the one-past convention. `distance` dispatches by iterator category, using subtraction for random access and iteration for input iterators.

## Dependencies
Depends on `size_t` proxy, type traits, and libc macros.

## Integration Points
Used by containers such as `array` and generic support algorithms.

## Risks
Only a subset of iterator machinery is implemented. Reverse iterator correctness depends on base iterator operations matching standard pointer-like behavior.

## Test/Build Signals
CMake target support is indirect through users such as `array`; compile tests should cover random-access and input-style distance.
