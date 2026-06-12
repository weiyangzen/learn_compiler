# Research: sources/llvm-project/libc/src/__support/FPUtil/generic/div.h

## Purpose
Implements a generic, constexpr-capable IEEE-754 division helper `fputil::generic::div<OutType, InType>` for floating point inputs where the output type is no wider than the input type. It covers special values, errno/fenv signaling, and correctly rounded conversion through `DyadicFloat`.

## Important APIs/Data Structures
The central API is the templated `div` function. It uses `FPBits` for classification and payload extraction, `DyadicFloat` for normalized significand/exponent arithmetic, `Sign` for result sign tracking, and `raise_except_if_required`/`set_errno_if_required` for libc math error semantics.

## Control Flow
The function first decodes both operands, computes the sign, and handles NaNs, infinities, zeros, invalid `inf / inf` and `0 / 0`, and divide-by-zero. Normal operands are converted to dyadic floats, then a restoring binary division loop computes `OutFPBits::FRACTION_LEN + 3` quotient bits plus sticky information before converting the dyadic result back to `OutType`.

## Dependencies
It depends on errno and fenv macro headers, `FPBits`, `FEnvImpl`, `BasicOperations`, `dyadic_float`, libc type traits/bit helpers, and optimization/config macros.

## Integration Points
This is a backend arithmetic primitive for libc math routines that need portable division without relying on hardware instructions. Its output conversion delegates rounding and exception signaling to `DyadicFloat::as`.

## Risks
NaN payload narrowing shifts by the difference between input and output fraction widths, so it assumes the template size constraint is respected. The division loop uses input storage for quotient and remainder, so future wider or unusual formats need careful precision review. Correct FE_INVALID, FE_DIVBYZERO, errno, sticky-bit, and sign-of-zero behavior are key compatibility risks.

## Test/Build Signals
Build coverage comes from template instantiation in math targets using generic division. Tests should exercise all rounding modes, subnormal operands, exact/inexact quotients, payload-preserving quiet NaNs, signaling NaNs, signed zeros, infinities, divide-by-zero, and `OutType` narrower than `InType`.
