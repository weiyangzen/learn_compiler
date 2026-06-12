# Research: sources/linux/include/linux/range.h

## Purpose
This header defines a simple inclusive 64-bit range type plus helpers for range length, containment, overlap, insertion, merging, subtraction, sorting, and construction.

## Important APIs/data structures
`struct range` has inclusive `start` and `end` fields. Inline helpers are `range_len()`, `range_contains()`, and `range_overlaps()`. External APIs are `add_range()`, `add_range_with_merge()`, `subtract_range()`, `clean_sort_range()`, and `sort_range()`. `DEFINE_RANGE()` constructs a literal `struct range`.

## Control flow
Callers maintain arrays of `struct range`. They add raw ranges, optionally merge overlaps, subtract excluded intervals, sort ranges, and clean invalid or overlapping entries before using the final interval set.

## Dependencies
It includes `linux/types.h` for `u64` and boolean support from the kernel type environment.

## Integration points
Range arrays are commonly used for memory maps, resource windows, reserved regions, and architecture setup code that needs compact interval manipulation without owning a heavier data structure.

## Risks
Ranges are inclusive; `range_len()` computes `end - start + 1`, so invalid ranges where `end < start` underflow. Callers must size the array (`az`) correctly and respect returned counts from add/clean helpers.

## Test/build signals
Build signals are consumers compiling with the helper prototypes. Runtime/unit signals include adding adjacent and overlapping ranges, subtracting head/middle/tail intervals, sorting unsorted arrays, and rejecting or cleaning invalid intervals.
