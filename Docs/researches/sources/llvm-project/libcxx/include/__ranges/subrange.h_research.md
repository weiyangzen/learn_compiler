# Research: sources/llvm-project/libcxx/include/__ranges/subrange.h

## Purpose
Implements `std::ranges::subrange`, a lightweight view over an iterator/sentinel pair with optional stored size.

## Important APIs/Data Structures
`subrange<_Iter, _Sent, _Kind>` stores `__begin_`, `__end_`, and conditionally `__size_` when the subrange is sized but the sentinel is not sized. It defines `subrange_kind`, tuple integration, `get`, and `borrowed_subrange_t`.

## Control Flow
Constructors accept iterator/sentinel, iterator/sentinel/size, borrowed ranges, and borrowed ranges with size. `size()` either returns the stored size or computes `end - begin`. `advance`, `next`, and `prev` adjust begin and update stored size when present.

## Dependencies
Uses iterator/sentinel concepts, borrowed-range machinery, range access/size, tuple traits, conversion concepts preventing slicing pointer conversions, assertions, and `view_interface`.

## Integration Points
Used broadly by views and algorithms as a range return type. It is always a borrowed range and is tuple-like through `tuple_size`, `tuple_element`, and `ranges::get`.

## Risks
Stored-size consistency is asserted when sized sentinels are available. Move-only iterators affect `begin()` overload selection. Pair-like conversion must avoid unsafe pointer slicing.

## Test/Build Signals
Available in C++20 and later. Tests should cover sized/unsized kinds, stored-size path, CTAD, tuple decomposition, borrowed-range construction, move-only iterators, invalid size hint assertions, and `advance` updates.
