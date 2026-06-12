# Research: sources/llvm-project/clang-tools-extra/clang-reorder-fields/Designator.h

## Purpose
The header declares designator helper classes used to rewrite aggregate initializer expressions after field reordering.

## Important APIs and Data Structures
`Designator` is a tagged union with kinds `STRUCT`, `ARRAY`, and `ARRAY_RANGE`, storing a `QualType` plus iterator/index metadata. `Designators` wraps a list of designators and exposes validation, advancement, string rendering, size, and iteration.

## Control Flow
Constructors initialize designator state from either implicit initializer position or explicit designated initializer syntax. `advanceToNextField` and `enterImplicitInitLists` keep the list aligned with source initializer order.

## Dependencies
It depends on Clang declaration, expression, and type APIs.

## Integration Points
The reorder action compares `Designators` lexicographically under a reordered struct mapping and uses `toString` as a source prefix when making initializer expressions explicitly designated.

## Risks
The union stores non-trivial iterator-like values without explicit constructors/destructors beyond aggregate initialization, so changes to member types require care. `getStructIter` and related accessors assert tag correctness.

## Test/Build Signals
Compile coverage validates tagged-union usage. Behavioral tests should exercise nested designator lists and invalid states returned by `isValid`.
