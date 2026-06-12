# Research: sources/llvm-project/libcxx/include/__type_traits/remove_volatile.h

## Purpose
Implements `std::remove_volatile`, removing top-level volatile qualification.

## Important APIs/Data Structures
`remove_volatile<T>`, internal `__remove_volatile_t<T>`, and C++14 `remove_volatile_t<T>` provide the transformed type.

## Control Flow
Compiler builtin path delegates to `__remove_volatile`; fallback primary returns `T` and `volatile T` specialization returns `T`.

## Dependencies
Only includes `__config`.

## Integration Points
Used by `remove_cv`-style composition and any code canonicalizing volatile-qualified types.

## Risks
Only top-level volatile is removed; volatile pointees and referenced types follow normal C++ rules.

## Test/Build Signals
Static assertions should cover volatile objects, const volatile objects, references, pointers to volatile, and aliases.
