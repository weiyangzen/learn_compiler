# Research: sources/llvm-project/libc/src/__support/CPP/type_traits/is_class.h

## Purpose
Classifies class types excluding unions.

## Important APIs/Data Structures
`is_class<T>` and `_v`.

## Control Flow
Uses pointer-to-member test and excludes `is_union_v<T>`.

## Dependencies
Depends on `is_union` and true/false types.

## Integration Points
Used by object/category traits.

## Risks
Compiler behavior around incomplete types should be checked.

## Test/Build Signals
Static assertions for struct, union, enum, primitive.
