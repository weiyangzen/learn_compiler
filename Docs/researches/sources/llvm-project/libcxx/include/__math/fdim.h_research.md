# Research: sources/llvm-project/libcxx/include/__math/fdim.h

## Purpose

`fdim.h` provides libc++ internal overloads for `std::__math::fdim`, the positive difference operation.

## Important APIs and Data Structures

- `fdim(float, float)`, `fdim(double, double)`, and `fdim(long double, long double)` call `__builtin_fdim*`.
- The arithmetic template is enabled for arithmetic inputs and returns `__promote_t<_A1, _A2>`.
- A static assertion prevents the template from shadowing exact promoted overloads.

## Control Flow

Exact floating overloads directly invoke builtins. Mixed arithmetic overloads promote arguments to the common result type and delegate to the matching overload.

## Dependencies

The header depends on `enable_if`, `is_arithmetic`, `_IsSame`, and `promote`.

## Integration Points

It is part of libc++'s internal `<cmath>` implementation layer and is consumed by public math overload wiring.

## Risks

NaN propagation, signed-zero handling, and overflow behavior are delegated to compiler builtins. Incorrect promotion constraints could cause ambiguous overloads or recursion.

## Test and Build Signals

Tests should cover `x > y`, `x <= y`, NaN inputs, mixed integer/floating calls, return type promotion, and successful compilation on supported compilers.
