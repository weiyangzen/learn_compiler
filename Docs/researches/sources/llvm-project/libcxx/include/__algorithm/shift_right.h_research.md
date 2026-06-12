# Research: sources/llvm-project/libcxx/include/__algorithm/shift_right.h

## Purpose
Implements `std::shift_right`, moving elements toward the end of a range by `n` positions and returning the new logical beginning.

## Important APIs/Data Structures
Defines public `shift_right` with internal category-sensitive logic for forward, bidirectional, and random-access iterators. Important data structures are iterator category tags and move-backward behavior.

## Control Flow
For nonpositive `n`, it returns `first`; for shifts at least the range size, it returns `last`. Bidirectional/random-access cases move elements backward from the end to preserve overlapping values. Forward-only cases compute cycles through source and destination positions because backward traversal is unavailable.

## Dependencies
Depends on move/move_backward style algorithms, iterator operations, iterator traits, and utility move support.

## Integration Points
Provides the C++20 right-shift algorithm and shares movement primitives with rotate and copy/move algorithms. It must work for classic iterator policies in `<algorithm>`.

## Risks
Forward-iterator logic is the highest-risk path because overlap must be handled without reverse traversal. Edge cases for `n` equal to size and returned iterator identity are important.

## Test/Build Signals
Tests should cover forward-only iterators, bidirectional iterators, move-only values, `n <= 0`, `n >= size`, constexpr execution, and exact returned new-begin iterator.
