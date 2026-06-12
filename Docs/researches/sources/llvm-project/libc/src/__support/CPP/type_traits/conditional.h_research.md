# Research: sources/llvm-project/libc/src/__support/CPP/type_traits/conditional.h

## Purpose
Selects one of two types based on a boolean template argument.

## Important APIs/Data Structures
`conditional<B, T, F>` and `conditional_t<B, T, F>`.

## Control Flow
Primary chooses `T`; `false` specialization chooses `F`.

## Dependencies
Depends on `type_identity`.

## Integration Points
Used throughout traits and generic APIs.

## Risks
Must not instantiate unchosen type assumptions beyond template arguments.

## Test/Build Signals
Static assertions for true/false selection.
