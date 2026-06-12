# Research: sources/llvm-project/flang/lib/Evaluate/int-power.h

## Purpose
`int-power.h` provides template helpers for computing integer powers of real or complex evaluate scalars while preserving `RealFlag` information and target rounding behavior.

## Important APIs and Data Structures
- `TimesIntPowerOf(factor, base, power, rounding)` computes `factor * base**power` for integer `power`.
- `IntPower(base, power, rounding)` computes `base**power` by calling `TimesIntPowerOf()` with a typed one value.
- `ValueWithRealFlags<REAL>` carries both the computed scalar and accumulated floating-point flags.
- The `REAL` concept used here is the evaluate scalar API supporting `IsNotANumber()`, `IsZero()`, `IsInfinite()`, `Multiply()`, `Divide()`, `FromInteger()`, and `NotANumber()`.
- The `INT` concept is the evaluate integer API supporting sign tests, absolute value, leading-zero count, bit tests, and compile-time `bits`.

## Control Flow
The function starts from `factor`. NaN bases immediately produce NaN and set `InvalidArgument`. Zero powers preserve `factor`, while flagging invalid argument when the base is zero or infinite. Nonzero powers use exponentiation by squaring: take the absolute value of the exponent, compute the number of significant bits, square the base as needed, and multiply or divide the result by selected powers depending on exponent bits and sign.

## Dependencies
- `flang/Evaluate/target.h` for `TargetCharacteristics::defaultRounding`, `Rounding`, and `ValueWithRealFlags` dependencies.
- Evaluate real, complex, and integer scalar classes provide the arithmetic and flag-accumulation methods.

## Integration Points
- Used by folding code that needs exact evaluate-side integer exponentiation rather than delegating to host `pow`.
- Handles real and complex values uniformly as long as the scalar type implements the required API.
- The `rounding` parameter lets callers use target-specific rounding from folding context or default target characteristics.

## Risks
- Very large exponents can accumulate many flags; callers must preserve and report the returned `ValueWithRealFlags`.
- Negative exponents require division and can introduce divide-by-zero or overflow behavior through the scalar `Divide()` implementation.
- The special handling of `0**0` and `Inf**0` sets invalid argument flags, so callers must expect flag-bearing results even when the numeric result remains one times factor.
- Correctness depends on `INT::ABS()` and `LEADZ()` behavior for the most negative representable exponent.

## Test and Build Signals
- Header-only template code is compiled only through users; failures appear in folding translation units that include it.
- Useful tests include positive, zero, and negative exponents; NaN, zero, and infinite bases; complex bases; overflow/underflow; and non-default rounding modes.
