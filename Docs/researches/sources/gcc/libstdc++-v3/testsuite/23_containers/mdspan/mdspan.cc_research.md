# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/mdspan.cc

## Purpose
Omnibus integration test for `std::mdspan` itself.

## Important APIs/Data Structures
Touches typedefs, rank/extents metadata, class traits, default construction, conversions from other mdspans, deduction from pointers and shapes, custom accessors, raw indexing, swap, and noexcept propagation.

## Control Flow
The file proceeds in layers: type and property checks, constructor and deduction-guide coverage, custom integer-like and accessor integration, indexing through packs and shape containers, then swap and noexcept behavior in `main`.

## Dependencies
System/library headers: <mdspan>, <testsuite_hooks.h>, <stdexcept>. Local test helpers: "int_like.h", "layout_like.h".

## Integration Points
It is the point where extents, mappings, accessors, and integer-like argument rules all meet, so it provides the clearest end-to-end signal for the mdspan implementation in this subset.

## Risks
Because it is broad, a failure here often needs to be correlated with lower-level extents or mapping tests to identify the real regression source.

## Test/Build Signals
Primary dg directives: { dg-do run { target c++23 } }
