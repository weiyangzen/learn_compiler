# Research: sources/llvm-project/libcxx/test/support/make_implicit.h

## Purpose
Offers a small helper for constructing a type using copy-list-initialization so tests can distinguish implicit construction from explicit construction.

## Important APIs/Data Structures
The sole API is `template <class T, class... Args> T make_implicit(Args&&... args)`.

## Control Flow
The function forwards arguments into `return { ... };`, forcing implicit list construction of `T`.

## Dependencies
Depends only on `<utility>` for `std::forward`.

## Integration Points
Constructor and conversion tests use this helper when they need an expression that fails for explicit constructors but succeeds for implicit constructors.

## Risks
Brace initialization can select initializer-list constructors or trigger narrowing diagnostics; tests using it must account for list-initialization rules.

## Test/Build Signals
Compilation is the signal. If a target constructor is explicit, substitution or overload resolution should fail in the surrounding test.
