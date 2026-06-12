# Research: sources/llvm-project/libcxx/include/__type_traits/remove_reference.h

## Purpose
Implements `std::remove_reference` and libc++ internal reference stripping.

## Important APIs/Data Structures
`remove_reference<T>`, `__libcpp_remove_reference_t<T>`, and C++14 `remove_reference_t<T>` expose the non-reference type.

## Control Flow
The compiler-builtin path uses `__remove_reference_t`/`__remove_reference`; fallback specializations strip `T&` and `T&&`.

## Dependencies
Only includes `__config`.

## Integration Points
Central to `move`, `forward`, `declval`, cvref traits, and many forwarding constructors.

## Risks
Function and array reference types must retain the underlying function/array type correctly. No cv qualifiers are removed.

## Test/Build Signals
Static assertions should cover lvalue/rvalue references, non-reference types, arrays, functions, and alias templates.
