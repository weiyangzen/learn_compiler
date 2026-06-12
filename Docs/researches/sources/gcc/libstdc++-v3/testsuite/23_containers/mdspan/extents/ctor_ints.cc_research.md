# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/extents/ctor_ints.cc

## Purpose
Covers the integer-pack constructors for `std::extents` and `std::dextents`.

## Important APIs/Data Structures
Checks argument-count rules, integer-like eligibility, explicitness, and successful construction from full-rank versus dynamic-only packs.

## Control Flow
The file first uses traits and a consteval explicitness probe to reject or classify constructor participation, then `test_all` builds a common 1x2x3 shape through several accepted pack forms.

## Dependencies
System/library headers: <mdspan>, <testsuite_hooks.h>.

## Integration Points
This constructor surface is reused by deduction guides and `mdspan` shape constructors, so catching regressions here simplifies diagnosis across the rest of the mdspan suite.

## Risks
It focuses on constructor participation and shape preservation, not on large-boundary or overflow scenarios.

## Test/Build Signals
Primary dg directives: { dg-do run { target c++23 } }
