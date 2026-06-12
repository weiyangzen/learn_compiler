# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/class_mandate_neg.cc

## Purpose
Negative test for top-level `std::mdspan` mandates, especially the requirement that the extents argument be a real `std::extents` specialization and that accessor element types match.

## Important APIs/Data Structures
Targets invalid `std::mdspan<double, ExtentsLike>` and a mismatched `std::mdspan<float, E, L, std::default_accessor<double>>` instantiation.

## Control Flow
Two constexpr helpers intentionally instantiate ill-formed `mdspan` types and are forced through `static_assert`, so the compilation failure happens in constant-evaluated template instantiation paths.

## Dependencies
System/library headers: <cstdint>. Local test helpers: "layout_like.h".

## Integration Points
This file guards the outermost contract before any layout, accessor, or indexing behavior is exercised elsewhere in the mdspan testsuite.

## Risks
It is diagnostic-sensitive and checks rejection more than exact wording, so internal static-assert refactors can require prune-string updates without semantic changes.

## Test/Build Signals
Primary dg directives: { dg-do compile { target c++23 } }; { dg-prune-output "Extents must be a specialization of std::extents" }; { dg-prune-output "no type named '_Storage'" }; { dg-prune-output "non-constant condition" }; ...
