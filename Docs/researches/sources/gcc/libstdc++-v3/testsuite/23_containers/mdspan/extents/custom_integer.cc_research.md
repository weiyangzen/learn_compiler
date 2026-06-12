# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/extents/custom_integer.cc

## Purpose
Stress-tests extents construction with custom integer-like wrappers that vary copyability and conversion category.

## Important APIs/Data Structures
Relies on the `int_like.h` helper types and a local `has_ctor` concept to separate pack-constructor participation from shape-constructor participation.

## Control Flow
The test first feeds arrays and spans of custom integer-like values through shape constructors, then separately probes direct integer-pack construction and validates the shapes for accepted combinations.

## Dependencies
System/library headers: <mdspan>, <testsuite_hooks.h>. Local test helpers: "../int_like.h".

## Integration Points
It gives the rest of the mdspan suite a single place to pin down what “integer-like” means for extents construction before those same wrappers flow into mappings and mdspans.

## Risks
The expectations are intentionally sensitive to reference qualifiers and deleted copy/move operations, so small wording changes can flip several cases at once.

## Test/Build Signals
Primary dg directives: { dg-do run { target c++23 } }
