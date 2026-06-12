# Research: sources/llvm-project/libcxx/include/__type_traits/type_identity.h

## Purpose
Implements `std::type_identity` and an internal identity metafunction.

## Important APIs/Data Structures
`__type_identity<T>`, `__type_identity_t<T>`, public `type_identity<T>`, and C++20 `type_identity_t<T>` all expose `T` unchanged.

## Control Flow
Instantiation simply publishes a nested `type`; no transformation is performed.

## Dependencies
Only includes `__config`.

## Integration Points
Used to inhibit template argument deduction and to express identity transforms in public and internal metaprogramming.

## Risks
The main risk is accidental replacement with an alias where a non-deduced context or class template is required.

## Test/Build Signals
Static assertions should confirm identity for cv/ref, arrays, functions, and public C++20 availability.
