# Research: sources/gcc/libstdc++-v3/testsuite/23_containers/mdspan/int_like.h

## Purpose
Defines reusable integer-like test doubles for the mdspan testsuite.

## Important APIs/Data Structures
The core data structures are `CustomIndexKind`, `CustomIndexType<Kind, Copyable>`, the aliases such as `IntLike` and `ThrowingInt`, and sentinels like `NotIntLike` and `StructuralInt`.

## Control Flow
The header contains only constrained constructors and conversion operators; downstream tests instantiate those types under concepts, traits, and overload sets to probe acceptance rules.

## Dependencies
Header-only helper with no direct includes in this file; it relies on the including translation units and the libstdc++ testsuite environment.

## Integration Points
It is shared by extents, mapping, access, and submdspan tests, so it provides a common vocabulary for all integer-like constraint questions in this subset.

## Risks
Changing one conversion operator here can invalidate many tests at once, which is useful for consistency but increases blast radius during refactors.

## Test/Build Signals
Header-only helper with no standalone dg directives; the signal is successful inclusion and the downstream behavior of the translation units that use it.
