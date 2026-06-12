# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/submdspan/canonical_slices.cc

## Purpose
Positive test for `std::canonical_slices`, the slice-normalization utility behind `subextents` and `submdspan`.

## Important APIs/Data Structures
Checks scalar collapse, pair-like range normalization, triple/range-slice normalization, and direct `extent_slice` canonicalization while preserving compile-time constants where possible.

## Control Flow
Helper groups like `test_scalar`, `test_pair`, `test_triple`, and `test_extent_slice` compare both values and deduced types of the canonicalized outputs, then `test_all` runs the combined suite.

## Dependencies
System/library headers: <mdspan>, <testsuite_hooks.h>, <cstddef>, <cstdint>.

## Integration Points
This file validates the normalization layer that later submdspan shape and mapping tests rely on, making failures much easier to localize than if only end-to-end slice tests existed.

## Risks
The coverage is strong on constant-wrapper propagation but still centered on representative one-dimensional examples rather than every possible integral type or rank.

## Test/Build Signals
Primary dg directives: { dg-do run { target c++26 } }
