# Research: sources/llvm-project/libcxx/include/__algorithm/ranges_ends_with.h

## Purpose

`ranges_ends_with.h` implements `ranges::ends_with`, checking whether one range has another range as its suffix.

## Important APIs/Data Structures

`ranges::__ends_with` contains bidirectional fast paths, offset-based helpers, sized-range shortcuts, and iterator/range overloads using `ranges::equal`. Visible declarations/signals in this header include `__ends_with`, `_Iter1`, `_Sent1`, `_Iter2`, `_Sent2`, `_Pred`, `_Proj1`, `_Proj2`, `_Offset`, `__ends_with_fn_impl_bidirectional`, `__ends_with_fn_impl`, `__ends_with_fn_impl_with_offset`, `move`.

## Control Flow

For bidirectional common ranges it compares reversed suffixes; otherwise it computes distances or sizes, rejects longer suffixes, advances the first range to the suffix start, and compares.

## Dependencies

Direct dependencies are algorithm helpers `__algorithm/ranges_equal.h`, `__algorithm/ranges_starts_with.h` and support headers `__config`, `__functional/identity.h`, `__functional/ranges_operations.h`, `__functional/reference_wrapper.h`, `__iterator/advance.h`, `__iterator/concepts.h`, `__iterator/distance.h`, `__iterator/indirectly_comparable.h`, `__iterator/reverse_iterator.h`, `__ranges/access.h`, ....

## Integration Points

It integrates `ranges::starts_with`, `ranges::equal`, reverse iterators, distance/advance, size, predicates, and projections.

## Risks

Empty suffix handling, sized versus unsized dispatch, and avoiding multiple-pass assumptions for input ranges are the subtle areas.

## Test/Build Signals

Tests should cover empty suffix, suffix longer than input, exact match, mismatch near end, bidirectional and input ranges, sized shortcuts, projections, and custom predicates.
