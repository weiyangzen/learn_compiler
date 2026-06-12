# Research: sources/llvm-project/libcxx/include/__ranges/counted.h

## Purpose
Defines `views::counted`, creating a view over `count` elements starting at an iterator.

## Important APIs/Data Structures
The CPO `ranges::views::counted` chooses among `span`, `subrange(it, it + count)`, or `subrange(counted_iterator(it, count), default_sentinel)` depending on iterator strength.

## Control Flow
For contiguous iterators it returns a `span` from `to_address` and count. For random-access iterators it returns a bounded `subrange`. For all other input/output iterators it wraps the iterator in `counted_iterator` and pairs it with `default_sentinel`.

## Dependencies
Uses iterator concepts and traits, `counted_iterator`, `default_sentinel`, `subrange`, `span`, `to_address`, and forwarding utilities.

## Integration Points
Part of `ranges::views` CPO set. It is a lightweight factory used directly by users and potentially by other range utilities that need counted traversal.

## Risks
The contiguous overload deliberately avoids return-type SFINAE because `to_address` is not SFINAE-friendly. Negative counts are not guarded here and follow standard preconditions. Returning `span` changes the exact type relative to weaker iterator categories.

## Test/Build Signals
Tests should cover pointer and contiguous iterators, random-access non-contiguous iterators, input iterators, count zero, type selection, and invalid iterator rejection.
