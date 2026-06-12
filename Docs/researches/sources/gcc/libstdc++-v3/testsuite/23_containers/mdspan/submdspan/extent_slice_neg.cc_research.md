# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/submdspan/extent_slice_neg.cc

## Purpose
Negative compile test for invalid `extent_slice` component types.

## Important APIs/Data Structures
Specifically rejects floating-point offset, extent, or stride arguments by forcing the library constraints on `std::extent_slice(...)` to fire.

## Control Flow
A generic constexpr helper forms the invalid slice and is instantiated under `static_assert` for several bad type combinations.

## Dependencies
System/library headers: <mdspan>, <cstdint>.

## Integration Points
This is the narrowest guard on slice-object formation before the richer canonical-slice and subextents validation layers come into play.

## Risks
It is intentionally minimal and proves only that clearly non-integer-like components are rejected.

## Test/Build Signals
Primary dg directives: { dg-do compile { target c++26 } }; { dg-prune-output "static assertion failed" }
