# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/layout_traits.h

## Purpose
Supplies helper traits that let one test body cover left, right, and padded layout families.

## Important APIs/Data Structures
Important pieces are `PaddingSide`, `is_left_padded`, `is_right_padded`, `DeducePaddingSide`, and the `LayoutTraits<...>` specializations that normalize extents, arrays, tuples, and padded-stride access.

## Control Flow
The header is purely compile-time infrastructure: it rewrites rank order or padding-side decisions so the surrounding tests can express mirrored left/right expectations with one code path.

## Dependencies
System/library headers: <algorithm>.

## Integration Points
Most padded-layout and submdspan-mapping tests in this subset depend on it to avoid duplicating large left/right matrices.

## Risks
A wrong helper here can skew many tests simultaneously, especially the reversed-order handling for right-oriented layouts.

## Test/Build Signals
Header-only helper with no standalone dg directives; the signal is successful inclusion and the downstream behavior of the translation units that use it.
