# Research: sources/llvm-project/libc/src/__support/CPP/type_traits/is_const.h

## Purpose
Classifies const-qualified types.

## Important APIs/Data Structures
`is_const<T>` and `_v`.

## Control Flow
Primary false; `const T` specialization true.

## Dependencies
Depends on true/false types.

## Integration Points
Used by span compatibility, pointer marshalling, and generic traits.

## Risks
References to const objects are not const types until references are removed.

## Test/Build Signals
Static assertions for const, non-const, and references.
