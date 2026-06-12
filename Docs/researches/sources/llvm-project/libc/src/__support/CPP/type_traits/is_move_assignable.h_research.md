# Research: sources/llvm-project/libc/src/__support/CPP/type_traits/is_move_assignable.h

## Purpose
Checks move assignment support.

## Important APIs/Data Structures
`is_move_assignable<T>` and `_v`.

## Control Flow
Builds on `is_assignable<T&, T&&>`.

## Dependencies
Depends on `is_assignable`.

## Integration Points
Used by atomic constraints and generic validation.

## Risks
Reference collapsing and deleted assignment cases depend on underlying trait.

## Test/Build Signals
Static assertions for movable and non-movable types.
