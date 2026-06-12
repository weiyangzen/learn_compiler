# Research: sources/llvm-project/libcxx/include/__type_traits/remove_pointer.h

## Purpose
Implements `std::remove_pointer`, removing one pointer layer and top-level cv on that pointer.

## Important APIs/Data Structures
`remove_pointer<T>`, internal `__remove_pointer_t<T>`, and C++14 `remove_pointer_t<T>` support raw pointer forms including `T* const`, `T* volatile`, and `T* const volatile`.

## Control Flow
Builtin path delegates to `__remove_pointer`; fallback partial specializations match pointer cv spellings and return the pointee type.

## Dependencies
Only includes `__config`.

## Integration Points
Used by pointer traits, allocators, and public type-trait consumers.

## Risks
Pointer-to-member and smart pointer types are not raw pointers and must be unchanged. Only one pointer layer is removed.

## Test/Build Signals
Static assertions should cover raw pointer cv, multi-level pointers, function pointers, pointer-to-member non-matches, and aliases.
