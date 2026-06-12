# Research: sources/llvm-project/libcxx/test/libcxx/algorithms/cpp17_iterator_concepts.verify.cpp

## Purpose
This C++20 verify test checks libc++ internal `__cpp17_*_iterator` concepts against many malformed iterator types, ensuring each legacy iterator category rejects missing or invalid operations.

## Important APIs/Data Structures
The file includes `<__iterator/cpp17_iterator_concepts.h>` and defines a hierarchy of intentionally deficient iterator structs: missing dereference/increment, non-copyable/movable, unsigned difference type, non-equality comparable, invalid postincrement, missing bidirectional decrement, and many random-access operator gaps.

## Control Flow
Compilation instantiates checks grouped by helper functions such as `check_iterator_requirements`, `check_input_iterator_requirements`, `check_forward_iterator_requirements`, `check_bidirectional_iterator_requirements`, and `check_random_access_iterator`. Expected diagnostics mark the failures.

## Dependencies
It uses internal iterator concept headers, `<__iterator/iterator_traits.h>`, `<compare>`, and `<cstddef>`. Lit excludes pre-C++20.

## Integration Points
The test protects libc++'s legacy iterator concept emulation used by algorithms and iterator utilities that still reason in C++17 category terms.

## Risks
The file is broad and diagnostic-sensitive. A concept refactor could change which requirement fails first while still rejecting the iterator.

## Test/Build Signals
Passing verify output means malformed iterators are rejected at the intended concept boundary.
