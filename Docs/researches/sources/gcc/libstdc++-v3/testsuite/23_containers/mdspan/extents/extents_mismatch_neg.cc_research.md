# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/extents/extents_mismatch_neg.cc

## Purpose
Negative compile test for shape mismatches between runtime and static extents.

## Important APIs/Data Structures
Targets construction from another extents object, from integer packs, and from shape arrays when the supplied runtime values contradict static extents.

## Control Flow
Each mismatch is wrapped in a constexpr helper and forced through `static_assert` so the implementation must reject the precondition failure during constant evaluation.

## Dependencies
System/library headers: <cstdint>.

## Integration Points
This file complements the positive constructor tests by proving the constructors are not over-permissive when static extents would be violated.

## Risks
Only a few mismatch patterns are sampled, so it mainly acts as a guard rail around the core failure mode.

## Test/Build Signals
Primary dg directives: { dg-do compile { target c++23 } }; { dg-prune-output "non-constant condition for static assertion" }; { dg-prune-output "__glibcxx_assert" }
