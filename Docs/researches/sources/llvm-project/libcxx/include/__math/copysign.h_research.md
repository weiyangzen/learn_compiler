# Research: sources/llvm-project/libcxx/include/__math/copysign.h

## Purpose

`copysign.h` implements libc++'s internal `std::__math::copysign` overload set, preserving the magnitude of one arithmetic value and the sign bit of another.

## Important APIs and Data Structures

- `copysign(float, float)` calls `__builtin_copysignf`.
- `copysign(long double, long double)` calls `__builtin_copysignl`.
- The arithmetic template uses `__promote_t<_A1, _A2>` and calls `__builtin_copysign`.

## Control Flow

Overload resolution picks exact float/long double paths when possible. Mixed arithmetic and double cases flow through the template, which relies on promotion rules to determine the result type.

## Dependencies

The header depends on `__config`, `enable_if`, `is_arithmetic`, and `promote`.

## Integration Points

It feeds public `<cmath>` overloads and any internal math code that wants compiler builtin behavior without exposing global C names.

## Risks

Promotion behavior is central: mixed integral/floating arguments return the promoted floating type. Sign handling for zeros and NaNs depends on compiler builtin conformance to IEEE/C math semantics.

## Test and Build Signals

Relevant tests cover signed zero, NaN sign propagation, mixed arithmetic overloads, long double support, and successful builds on compilers providing the expected builtins.
