# Research: sources/llvm-project/libcxx/include/__cxx03/__algorithm/swap_ranges.h

## Purpose
`swap_ranges.h` implements C++03 `std::swap_ranges` and internal two-range swapping helpers.

## Important APIs/Data Structures
Internal overloads `__swap_ranges` support a two-iterator/two-sentinel form that stops at the shorter range and the classic two-iterator/one-output form that assumes the second range is long enough. The public API is `swap_ranges(first1,last1,first2)` returning the advanced second iterator.

## Control Flow
Both helpers iterate in lockstep, call `_IterOps<_AlgPolicy>::iter_swap` for each pair, advance iterators, and return the final iterator pair. The public overload forwards through `_ClassicAlgPolicy` and returns `.second`.

## Dependencies
It depends on iterator operations for policy-aware `iter_swap`, config macros, move utilities, and `pair`.

## Integration Points
This is a small `<algorithm>` primitive used directly by user code and available to other algorithms needing pairwise exchange. The sentinel-aware internal overload can support ranges-style internals even in the C++03 header partition.

## Risks
The public API assumes the second range has at least as many elements as the first. Overlapping ranges are governed by normal `iter_swap` behavior and may surprise callers for proxy iterators.

## Test/Build Signals
Build signals are successful instantiation for forward iterators and proxy/reference-like iterators. Test signals include correct final iterator, exact number of swaps, support for custom iter_swap via iterator operations, and no work for empty ranges.
