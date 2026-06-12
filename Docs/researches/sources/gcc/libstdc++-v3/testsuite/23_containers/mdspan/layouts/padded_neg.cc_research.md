# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/layouts/padded_neg.cc

## Purpose
Negative compile suite for padded-layout constructor and conversion preconditions.

## Important APIs/Data Structures
Covers invalid extents, invalid runtime padding values, non-representable padded sizes or strides, wrong `layout_stride` conversions, and incompatible same-pad or same-layout conversions.

## Control Flow
A long sequence of constexpr helpers constructs one invalid scenario each and is immediately forced through `static_assert`, ensuring rejection happens during template formation or constant evaluation.

## Dependencies
System/library headers: <mdspan>, <cstdint>. Local test helpers: "../layout_traits.h".

## Integration Points
This file constrains the acceptance surface that `padded.cc` later exercises positively, especially for the delicate conversion paths from `layout_stride` and runtime padding values.

## Risks
Because it is both large and diagnostic-oriented, small implementation refactors can change which failure reports first and require harness updates.

## Test/Build Signals
Primary dg directives: { dg-do compile { target c++26 } }; { dg-prune-output "padding_value must be representable as index_type" }; { dg-prune-output "non-constant condition for static assertion" }; { dg-prune-output "called in a constant expression" }; ...
