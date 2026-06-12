# Research: sources/llvm-project/libcxx/include/__numeric/saturation_arithmetic.h

## Purpose
Implements internal saturating arithmetic helpers and C++26 public saturating arithmetic APIs.

## Important APIs/data structures
Internal C++20 helpers are `__saturating_add`, `__saturating_sub`, `__saturating_mul`, `__saturating_div`, and `__saturating_cast`. C++26 public wrappers are `saturating_add`, `saturating_sub`, `saturating_mul`, `saturating_div`, and `saturating_cast`.

## Control flow
Add/sub use Clang elementwise saturation builtins when available or compiler overflow builtins with manual min/max selection. Multiply uses overflow detection and sign analysis. Divide asserts nonzero divisor and saturates signed minimum divided by -1. Cast clamps when source is outside target bounds.

## Dependencies
It depends on assertions, addressof, integer traits, comparison helpers for mixed signedness, and numeric limits.

## Integration points
Included by numeric facilities for C++26 saturation operations and available internally earlier for library implementation use.

## Risks
Division by zero remains undefined and is assertion-guarded. Signed overflow handling must avoid evaluating overflowing expressions. Compiler builtin availability changes implementation paths.

## Test/build signals
Tests should cover signed and unsigned min/max boundaries, all overflow directions, division edge cases, cast narrowing/widening across signedness, builtin and fallback paths, constexpr evaluation, and C++26 public API gating.
