# Research: sources/llvm-project/libcxx/include/__type_traits/underlying_type.h

## Purpose
Implements `std::underlying_type`, exposing the integral underlying type of enumeration types.

## Important APIs/Data Structures
`underlying_type<T>`, internal `__underlying_type_t<T>`, and C++14 `underlying_type_t<T>` wrap compiler builtin `__underlying_type` behind an enum-only SFINAE guard.

## Control Flow
`__underlying_type_impl<T, is_enum<T>::value>` either defines `type` for enums or remains empty for non-enums. GCC uses the guarded class path to avoid non-SFINAE builtin behavior.

## Dependencies
Depends on `is_enum.h` and `__config`.

## Integration Points
Used by `to_underlying`, enum conversions, and public `<type_traits>`.

## Risks
Non-enum types must fail by substitution rather than hard errors. Compiler-specific builtin quirks are explicitly handled.

## Test/Build Signals
Static assertions should cover scoped/unscoped enums, fixed underlying types, cv enum types, non-enum SFINAE, and alias availability.
