# Research: sources/gcc/libstdc++-v3/testsuite/std/concepts/concepts.object/movable.cc

## Purpose
Validates the `std::movable` concept for built-ins and several custom edge cases involving deleted moves, deleted assignment, and deleted free swap.

## Important APIs/Data Structures
The important API is `std::movable`; local types `NotTrivial`, `N1::Immovable`, `N2::Swappable`, `NotAssignable`, and `NotSwappable` cover the interesting edges.

## Control Flow
A flat set of `static_assert`s encodes which types should or should not satisfy the concept, relying entirely on compile-time evaluation.

## Dependencies
It includes `<concepts>` only.

## Integration Points
This is the object-concept layer built on top of move construction, assignment, and swap support.

## Risks
The `NotSwappable` positive case again depends on `ranges::swap` behavior rather than raw unqualified `swap` lookup, so it protects a subtle implementation detail.

## Test/Build Signals
The file passes when all `movable` assertions compile successfully.
