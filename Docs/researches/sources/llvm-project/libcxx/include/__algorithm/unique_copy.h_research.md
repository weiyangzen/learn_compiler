# Research: sources/llvm-project/libcxx/include/__algorithm/unique_copy.h

## Purpose
Implements `std::unique_copy`, copying the first element from each run of consecutive equivalent values to an output range.

## Important APIs/Data Structures
Defines category-sensitive `__unique_copy` helpers and public predicate/default overloads. Key structures include input iterator category, output iterator category/value type, predicate, projection, and cached last-copied value for single-pass outputs.

## Control Flow
The implementation copies the first input value if present, then scans remaining input. For each value not equivalent to the last emitted value, it writes to output and updates the comparison baseline. Different overloads handle whether the output can be read back or needs a local cache.

## Dependencies
Depends on comparator helpers, iterator operations and traits, identity, invoke/callability traits, copy/move utilities, and type traits for output/value handling.

## Integration Points
Complements `unique` and supports both classic `<algorithm>` and internal projected use. It must adapt to output iterators that are not readable.

## Risks
Single-pass output iterators are the subtle path because the previous output cannot always be inspected. Predicate/projection order and value caching can affect move-only or proxy types. Empty input must return the original output iterator.

## Test/Build Signals
Tests should cover output-only iterators, forward output iterators, custom predicates/projections, move-only-ish values where supported, empty ranges, and duplicate run boundaries.
