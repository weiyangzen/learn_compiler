# Research: sources/llvm-project/libcxx/include/__algorithm/set_difference.h

## Purpose
Implements `std::set_difference`, producing sorted elements from the first input range that are not consumed by equivalent elements in the second range.

## Important APIs/Data Structures
The internal `__set_difference` returns a result object containing final input and output iterators; public overloads expose comparator and default comparator forms. Important data structures are input/output iterator triples, comparator reference, and `_IterOps` copy helpers.

## Control Flow
The algorithm walks both sorted ranges. If the first element is less, it copies it to output; if the second is less, it advances the second range; otherwise it advances both to cancel one equivalent element. Once the second range is exhausted, it copies the remainder of the first range.

## Dependencies
Depends on comparator helpers, copy, iterator operations, iterator traits, and `move`.

## Integration Points
Feeds the classic set algorithm surface and likely ranges result plumbing through the internal helper. It relies on sorted-input and strict-weak-order contracts shared by all set algorithms.

## Risks
Incorrect advancement changes duplicate handling. Comparator violations or unsorted inputs produce unspecified logical results. Output overlap and result iterator propagation are also sensitive.

## Test/Build Signals
Tests should cover duplicates, empty first/second ranges, custom comparators, output iterator advancement, and sorted precondition debug checks where available.
