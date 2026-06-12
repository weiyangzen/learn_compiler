# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/extents/ctor_default.cc

## Purpose
Verifies the default-construction semantics for `std::extents`.

## Important APIs/Data Structures
Uses `rank`, `static_extent`, and `extent` to distinguish static dimensions from dynamic ones and to confirm the dynamic ones start at zero.

## Control Flow
Each helper default-constructs an extents object, walks every rank slot, and compares the runtime values against the expected static or zero dynamic state.

## Dependencies
System/library headers: <mdspan>, <cstdint>, <testsuite_hooks.h>.

## Integration Points
This is a base invariant for default-constructed mappings and rank-dynamic mdspans that appear in later tests.

## Risks
The file varies shapes more than index types, so it is best read as a shape-initialization check rather than a broad type-compatibility test.

## Test/Build Signals
Primary dg directives: { dg-do run { target c++23 } }
