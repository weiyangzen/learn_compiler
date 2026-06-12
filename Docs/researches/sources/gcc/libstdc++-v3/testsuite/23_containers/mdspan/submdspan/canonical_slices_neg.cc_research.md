# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/submdspan/canonical_slices_neg.cc

## Purpose
Negative compile suite for invalid `canonical_slices` inputs.

## Important APIs/Data Structures
Rejects rank mismatches, negative or oversized scalar indices, invalid pair bounds, invalid `extent_slice` components, and overflow-sensitive cases for unsigned index types.

## Control Flow
A sequence of constexpr helpers isolates each bad class of slice and forces it through `static_assert`, so the implementation must reject the invalid canonicalization during constant evaluation.

## Dependencies
System/library headers: <mdspan>, <cstdint>.

## Integration Points
It is the failure-side counterpart to `canonical_slices.cc` and an early guard for the rest of the submdspan pipeline.

## Risks
The file is intentionally dense and diagnostic-sensitive because constant-wrapper handling, overflow checks, and slice validation all interact here.

## Test/Build Signals
Primary dg directives: { dg-do compile { target c++26 } }; { dg-prune-output "static assertion failed" }; { dg-prune-output "__glibcxx_assert_fail" }; { dg-prune-output "__glibcxx_assert" }; ...
