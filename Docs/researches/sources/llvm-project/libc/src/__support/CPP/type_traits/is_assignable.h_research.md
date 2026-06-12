# Research: sources/llvm-project/libc/src/__support/CPP/type_traits/is_assignable.h

## Purpose
Checks whether assignment from `U` to `T` is well-formed.

## Important APIs/Data Structures
`is_assignable<T, U>` and `_v`.

## Control Flow
Uses compiler builtin when available or SFINAE test assigning `declval<U>()` to `declval<T>()`.

## Dependencies
Depends on bool constants, declval, and compiler feature macros.

## Integration Points
Feeds copy/move assignability traits and atomic constraints.

## Risks
Compiler builtin/fallback differences can affect edge cases.

## Test/Build Signals
Static assertions for assignable/non-assignable reference cases.
