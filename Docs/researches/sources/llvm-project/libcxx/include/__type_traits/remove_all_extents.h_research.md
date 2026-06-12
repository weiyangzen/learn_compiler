# Research: sources/llvm-project/libcxx/include/__type_traits/remove_all_extents.h

## Purpose
Implements `std::remove_all_extents`, removing every array dimension from a type.

## Important APIs/Data Structures
`remove_all_extents<T>`, internal `__remove_all_extents_t<T>`, and C++14 `remove_all_extents_t<T>` expose the stripped element type. Compiler builtin `__remove_all_extents` is used when available.

## Control Flow
Builtin path is a single type transform; fallback recursively peels `T[]` and `T[N]` until a non-array type remains.

## Dependencies
Only requires `__config`.

## Integration Points
Used by public `<type_traits>` and allocator/container code that needs an array element base type.

## Risks
Unknown-bound arrays and cv-qualified element types must preserve the correct cv on the final element. References should not be transformed as arrays.

## Test/Build Signals
Static assertions should cover scalar, bounded arrays, unbounded arrays, multidimensional arrays, and alias availability.
