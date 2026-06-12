# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/submdspan/subextents_neg.cc

## Purpose
Negative compile test for invalid `subextents` slice inputs.

## Important APIs/Data Structures
Rejects unrelated slice types, zero stride, out-of-bounds slices, oversized tuple ranges, and negative scalar or pair-like indices.

## Control Flow
Each invalid scenario is isolated in a constexpr helper and then forced through `static_assert`, so the library must reject it during constant evaluation.

## Dependencies
System/library headers: <mdspan>, <cstdint>.

## Integration Points
This is the failure-side partner to `subextents.cc` and an important precondition gate before full `submdspan` view construction.

## Risks
It is diagnostic-oriented and therefore somewhat brittle when validation order or internal assertion text changes.

## Test/Build Signals
Primary dg directives: { dg-do compile { target c++26 } }; { dg-prune-output "cannot decompose class type 'NotASlice'" }; { dg-prune-output "static assertion failed" }; { dg-prune-output "__glibcxx_assert_fail" }; ...
