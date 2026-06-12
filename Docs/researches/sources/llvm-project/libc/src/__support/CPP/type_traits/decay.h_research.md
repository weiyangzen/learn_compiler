# Research: sources/llvm-project/libc/src/__support/CPP/type_traits/decay.h

## Purpose
Implements standard-like type decay.

## Important APIs/Data Structures
`decay<T>` and `decay_t<T>`.

## Control Flow
Removes references, converts arrays/functions to pointers, otherwise removes cv qualifiers.

## Dependencies
Depends on conditional, add_pointer, is_array, is_function, remove_extent, remove_cv, remove_reference.

## Integration Points
Used by tuple, invoke, functional, and generic forwarding code.

## Risks
Array/function handling must be correct for callable dispatch.

## Test/Build Signals
Static assertions for arrays, functions, cv refs.
