# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/extents/class_mandates_neg.cc

## Purpose
Negative compile coverage for invalid `std::extents` specializations.

## Important APIs/Data Structures
Exercises unsupported `IndexType` choices and static extents that cannot be represented by that index type.

## Control Flow
The test declares invalid global `std::extents` objects so rejection happens during template formation without needing any runtime driver.

## Dependencies
System/library headers: <cstdint>.

## Integration Points
It anchors low-level extents validity for the rest of the mdspan tree; all mapping and view tests assume these class-template mandates are enforced first.

## Risks
The file samples only a small set of bad types and representability failures, so it acts as a sentinel rather than an exhaustive matrix.

## Test/Build Signals
Primary dg directives: { dg-do compile { target c++23 } }; { dg-prune-output "dynamic or representable as IndexType" }; { dg-prune-output "signed or unsigned integer" }; { dg-prune-output "invalid use of incomplete type" }; ...
