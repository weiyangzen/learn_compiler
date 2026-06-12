# Research: sources/llvm-project/libc/src/__support/CPP/type_traits/add_pointer.h

## Purpose
Adds a pointer layer after removing reference where possible.

## Important APIs/Data Structures
`add_pointer<T>` and `add_pointer_t<T>`.

## Control Flow
Compile-time helper attempts `remove_reference_t<T>*`; fallback preserves `T`.

## Dependencies
Depends on `remove_reference` and `type_identity`.

## Integration Points
Used by decay and invocation traits.

## Risks
Function/reference edge cases rely on SFINAE fallback.

## Test/Build Signals
Static assertions against standard-like add_pointer cases.
