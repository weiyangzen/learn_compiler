# Research: sources/llvm-project/libcxx/include/__math/exponential_functions.h

## Purpose

`exponential_functions.h` collects internal libc++ wrappers for exponential, scaling, decomposition, and power functions: `exp`, `frexp`, `ldexp`, `exp2`, `expm1`, `scalbln`, `scalbn`, and `pow`.

## Important APIs and Data Structures

- Each unary family has float, double, long double, and integral-to-double overloads.
- `frexp` additionally writes through an `int*` exponent parameter.
- `ldexp`, `scalbn`, and `scalbln` accept exponent arguments.
- `pow` supports exact floating overloads and a mixed arithmetic template returning `__promote_t<_A1, _A2>`.

## Control Flow

All wrappers are inline builtin calls. `pow`'s arithmetic template promotes both operands, asserts it is not duplicating an exact overload, then recursively dispatches to the promoted overload.

## Dependencies

The file uses type traits for arithmetic, integral, same-type checks, `enable_if`, and promotion. It depends on compiler builtins for all math operations.

## Integration Points

These wrappers back public `<cmath>` overloads and internal numeric formatting/parsing code that needs standard math behavior.

## Risks

Special values, overflow/underflow, errno, and floating environment behavior are inherited from builtins. The `pow` template must avoid ambiguous exact-overload recursion, guarded by the static assertion.

## Test and Build Signals

Useful signals include overload-resolution tests, special-value behavior for infinities/NaNs/subnormals, exponent boundary tests, mixed arithmetic `pow` tests, and cross-platform compiler builtin availability.
