# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/submdspan/submdspan_neg.cc

## Purpose
Negative compile test for invalid `std::submdspan` calls across the standard layouts.

## Important APIs/Data Structures
Covers scalar underflow and overflow, reversed tuple bounds, zero stride, and invalid `extent_slice` offsets or extents.

## Control Flow
A shared helper builds a valid mdspan, performs one bad `submdspan` call, and each invalid pattern is then instantiated for `layout_left`, `layout_right`, and `layout_stride` under `static_assert`.

## Dependencies
System/library headers: <mdspan>, <vector>.

## Integration Points
It is the final failure-side guard at the full subview API layer, after canonical-slice and subextents negative tests have already validated lower-level helpers.

## Risks
The repetition across layouts makes it strong as a regression net but also somewhat noisy when diagnostics move.

## Test/Build Signals
Primary dg directives: { dg-do compile { target c++26 } }; { dg-prune-output "static assertion failed" }; { dg-prune-output "__glibcxx_assert_fail" }; { dg-prune-output "non-constant condition" }; ...
