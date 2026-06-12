# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/layouts/empty.cc

## Purpose
Checks that mappings with any zero extent are treated as empty without overflow or bogus span-size arithmetic.

## Important APIs/Data Structures
The main APIs are `required_span_size()` and `stride(i)`, exercised across left, right, stride, and padded layouts with many signed and unsigned index types.

## Control Flow
Helpers build large static and dynamic extents that would overflow naive products unless the zero-extent fast path is respected, then verify zero span size and call every stride accessor only to ensure no undefined arithmetic leaks through.

## Dependencies
System/library headers: <mdspan>, <cstdint>, <algorithm>, <testsuite_hooks.h>.

## Integration Points
This protects a subtle but important safety invariant used by all layout implementations before larger indexing tests are even meaningful.

## Risks
It intentionally checks the zero-span and no-UB contract more than exact stride formulas for every empty-case permutation.

## Test/Build Signals
Primary dg directives: { dg-do run { target c++23 } }
