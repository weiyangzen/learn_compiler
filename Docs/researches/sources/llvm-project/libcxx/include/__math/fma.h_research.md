# Research: sources/llvm-project/libcxx/include/__math/fma.h

## Purpose

`fma.h` defines libc++ internal overloads for fused multiply-add, `std::__math::fma`.

## Important APIs and Data Structures

- Exact overloads exist for `float`, `double`, and `long double`.
- The arithmetic template accepts three arithmetic arguments and returns `__promote_t<_A1, _A2, _A3>`.
- All paths call `__builtin_fma*` after any needed promotion.

## Control Flow

Compile-time overload selection chooses exact builtins or promotes mixed arguments to a common result type. The template's static assertion avoids duplicating exact overloads.

## Dependencies

The file depends on `enable_if`, `is_arithmetic`, `_IsSame`, and `promote`.

## Integration Points

This is the internal implementation source for public `<cmath>` `fma` overloads and code needing a fused operation rather than separate multiply and add.

## Risks

Correctness depends on builtin fused semantics, especially rounding behavior. Platforms lacking true fused hardware may still rely on compiler/libm semantics. Promotion rules affect result type and precision.

## Test and Build Signals

Signals include type-promotion tests, comparison with known fused-rounding cases, NaN/infinity behavior, long double coverage, and compiler builtin availability in libc++ builds.
