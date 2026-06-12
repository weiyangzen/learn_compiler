# Research: sources/linux/include/linux/math64.h

## Purpose
Declares 64-bit integer division, modulo, scaling, and rounding helpers for kernel code, especially architectures where native 64-bit division is not directly emitted.

## Important APIs/Data Structures
- `div_u64()`, `div_s64()`, `div64_u64()`, `div64_s64()`, and matching remainder helpers provide explicit 64-bit division contracts.
- `div_u64_rem()` and `div_s64_rem()` return quotient while storing remainder.
- `DIV64_U64_ROUND_UP`, `DIV_ROUND_UP_ULL`, and closest/rounding helpers support common boundary-safe calculations.
- `mul_u64_u64_div_u64()` and related scaling helpers compute products divided by a denominator while managing large intermediates.

## Control Flow
Callers route wide arithmetic through these helpers instead of relying on compiler-emitted division. Many helpers are inline wrappers when architecture support exists and external functions otherwise.

## Dependencies
Depends on Linux type definitions, compiler helpers, and architecture-provided `asm/div64.h` support. It also pairs with generic arithmetic helpers from `math.h`.

## Integration Points
Used by timekeeping, block I/O, networking rates, memory sizing, and device drivers that need portable 64-bit math. Architecture implementations can override low-level division primitives.

## Risks
Division by zero remains caller responsibility. Some helpers truncate by design, while rounding helpers have different semantics; selecting the wrong one can skew timers, sizes, or rates. Product-then-divide helpers should be used where simple multiplication could overflow.

## Test/Build Signals
Build signals include architecture coverage for 32-bit and 64-bit targets. Runtime validation should cover large dividends/divisors, signed negative inputs, remainder correctness, rounding boundaries, and product overflow scenarios.
