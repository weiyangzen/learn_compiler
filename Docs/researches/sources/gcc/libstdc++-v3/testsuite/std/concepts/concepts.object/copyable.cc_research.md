# Research: sources/gcc/libstdc++-v3/testsuite/std/concepts/concepts.object/copyable.cc

## Purpose
Checks the composite `std::copyable` concept across trivial, non-trivial, move-only, partially copy-enabled, and swap-sensitive types.

## Important APIs/Data Structures
The key API is `std::copyable`; notable local types include `NotTrivial`, `N1::Immovable`, `Movable*` variants, `N2::Swappable`, `NotAssignable`, and `NotSwappable`.

## Control Flow
The file is a compile-time case table: each `static_assert` captures whether a given type meets the combined requirements of copy construction, assignment, movability, and swappability.

## Dependencies
It only includes `<concepts>`.

## Integration Points
This sits above the language-concept tests and ensures libstdc++ composes them correctly into the object-level concept users see.

## Risks
The `NotSwappable` positive case is non-obvious because `ranges::swap` still works despite a deleted free `swap`, so it is a likely regression point.

## Test/Build Signals
Successful compilation with all `copyable` assertions intact is the intended signal.
