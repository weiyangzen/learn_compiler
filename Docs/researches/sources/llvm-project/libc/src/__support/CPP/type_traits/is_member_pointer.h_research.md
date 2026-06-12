# Research: sources/llvm-project/libc/src/__support/CPP/type_traits/is_member_pointer.h

## Purpose
Classifies pointer-to-member types.

## Important APIs/Data Structures
`is_member_pointer<T>` and `_v`.

## Control Flow
Removes cv then detects `T U::*` specialization.

## Dependencies
Depends on `remove_cv` and bool constants.

## Integration Points
Used by scalar/category and invocation support.

## Risks
Must distinguish member pointers from ordinary pointers.

## Test/Build Signals
Static assertions for data member pointers, member function pointers, and regular pointers.
