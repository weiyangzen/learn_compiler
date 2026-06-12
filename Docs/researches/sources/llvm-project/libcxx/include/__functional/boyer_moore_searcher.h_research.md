# Research: sources/llvm-project/libcxx/include/__functional/boyer_moore_searcher.h

## Purpose
This C++17 header implements `std::boyer_moore_searcher` and `std::boyer_moore_horspool_searcher` for efficient pattern searching with random-access iterators.

## Important APIs/Data Structures
`_BMSkipTable` has a map-backed general specialization and a 256-entry array specialization for one-byte integral values with default hash/equality. `boyer_moore_searcher` stores the pattern iterators, predicate, pattern length, shared skip table, and suffix table. `boyer_moore_horspool_searcher` stores the pattern, predicate, length, and skip table.

## Control Flow
Construction builds the bad-character skip table; full Boyer-Moore also builds a good-suffix table using prefix computations over forward and reverse pattern views. Invocation rejects empty corpus, empty pattern, and too-short corpus, then scans right-to-left within each candidate window. On mismatch, Boyer-Moore advances by the max-like choice between bad-character and suffix shifts; Horspool advances by the skip value for the final window character.

## Dependencies
It depends on fill, hash, operations, iterator traits, shared pointers, pairs, arrays, limits, unordered maps, and allocation helpers.

## Integration Points
These searchers are consumed by standard search algorithms that accept searcher objects. They depend on `std::hash`, `std::equal_to<>`, and iterator value-type compatibility between pattern and corpus.

## Risks
The algorithms require random-access iterators and same value types. Shift-table construction is sensitive to signed difference types, empty patterns, one-byte array optimization, and custom hash/predicate semantics. Shared storage affects copy behavior.

## Test/Build Signals
Tests should cover matching, non-matching, empty pattern/corpus, pattern longer than corpus, repeated prefixes/suffixes, custom predicates and hashes, one-byte optimized tables, non-char value types, CTAD, and C++17 availability.
