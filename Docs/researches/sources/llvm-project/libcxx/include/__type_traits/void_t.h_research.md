# Research: sources/llvm-project/libcxx/include/__type_traits/void_t.h

## Purpose
Provides `std::void_t` and internal `__void_t` for detection idioms.

## Important APIs/Data Structures
`__void_t<Ts...>` and C++17 `void_t<Ts...>` always alias `void` after their template arguments are substituted.

## Control Flow
Substitution of the parameter pack happens first; if successful, the alias result is `void`.

## Dependencies
Only includes `__config`.

## Integration Points
Foundational for SFINAE detection in utility and container internals, including pointer-comparability probes.

## Risks
The alias should remain simple to preserve detection semantics. It does not short-circuit substitution failures inside the pack.

## Test/Build Signals
Compile tests should exercise successful detection, substitution failure in partial specialization contexts, and public C++17 availability.
