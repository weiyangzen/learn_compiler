# Research: sources/llvm-project/libcxx/include/__functional/bind.h

## Purpose
This header implements `std::bind`, placeholders, and the associated type traits `is_bind_expression` and `is_placeholder`.

## Important APIs/Data Structures
Public-facing pieces include `is_bind_expression`, `is_placeholder`, `placeholders::_1` through `_10`, `bind(F, args...)`, and `bind<R>(F, args...)`. Internals include `__mu` for transforming bound arguments, `__mu_return` and `__bind_return` for SFINAE-friendly return calculation, `__apply_functor`, `__bind`, and `__bind_r`.

## Control Flow
A bind object stores a decayed callable and a tuple of decayed bound arguments. On invocation, each bound argument is transformed: `reference_wrapper` unwraps to a reference, nested bind expressions are invoked with the call arguments, placeholders select the corresponding call argument, and ordinary bound values are passed by lvalue reference. The transformed arguments are then passed to `std::__invoke`; `__bind_r` additionally routes through `__invoke_r` to enforce the requested result type.

## Dependencies
It depends on weak result type support, functional forward declarations, decay and invoke traits, reference-wrapper detection, void detection, and `tuple`.

## Integration Points
`reference_wrapper` and placeholders are core integration points. The `is_bind_expression` specialization marks libc++ bind objects so nested binds work. Public placeholders are exported ABI symbols rather than inline constexpr objects to preserve ABI.

## Risks
Bind's template metaprogramming is sensitive to cv/ref qualification, placeholder indexes, nested bind expressions, and SFINAE. Placeholder ABI definitions must remain stable. Incorrect forwarding can silently alter reference semantics.

## Test/Build Signals
Tests should cover placeholder selection, nested bind expressions, `ref`/`cref`, const and non-const invocation, explicit result type binding, void returns, unavailable calls through SFINAE, exported placeholders, and C++03-disabled paths.
