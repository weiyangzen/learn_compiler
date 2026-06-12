# Research: sources/llvm-project/libcxx/include/__algorithm/partition_copy.h

## Purpose

`partition_copy.h` implements `std::partition_copy`, copying elements into separate true and false output ranges.

## Important APIs/Data Structures

`partition_copy` returns `pair<OutputIterator1, OutputIterator2>` and writes each input element to one of two outputs based on the predicate. Visible declarations/signals in this header include `_InputIterator`, `_OutputIterator1`, `_OutputIterator2`, `_Predicate`, `partition_copy`, `__pred`.

## Control Flow

It performs one linear scan, incrementing only the output iterator corresponding to the predicate result.

## Dependencies

Direct dependencies are support headers `__config`, `__iterator/iterator_traits.h`, `__utility/pair.h`.

## Integration Points

It provides a non-mutating counterpart to `partition` and is a source for ranges result aliases.

## Risks

Overlapping outputs or outputs aliasing the input can produce surprising behavior; predicate exceptions leave partially written outputs.

## Test/Build Signals

Tests should cover empty input, all true/all false, mixed ordering preservation within each output, output iterator results, and throwing predicates.
