# Research: sources/llvm-project/libcxx/include/__algorithm/shift_left.h

## Purpose
Implements `std::shift_left`, moving elements toward the beginning of a range by `n` positions and returning the new logical end.

## Important APIs/Data Structures
Defines public `shift_left(first,last,n)`. The meaningful data structures are iterator categories and `_IterOps` move/copy behavior selected through `std::move` style primitives.

## Control Flow
For `n <= 0`, it returns `last`. Otherwise it advances a trailing iterator by `n`; if that reaches the end, it returns `first`. The remaining suffix is moved into the front and the returned iterator marks the end of the retained sequence.

## Dependencies
Depends on algorithm move support, iterator advance/next operations, iterator traits, and libc++ config macros.

## Integration Points
Exposes the C++20 shifting algorithm from `<algorithm>`. It composes with libc++'s move implementation and iterator category support rather than doing raw assignments directly.

## Risks
Negative and oversized shifts must have the specified no-op/all-removed behavior. Move order matters for overlapping ranges, and iterator category assumptions must not require random access.

## Test/Build Signals
Tests should cover `n <= 0`, `n >= size`, move-only elements, forward iterators, random-access iterators, constexpr use, and returned iterator correctness.
