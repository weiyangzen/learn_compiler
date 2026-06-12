# Research: sources/llvm-project/libc/src/__support/FPUtil/generic/sqrt_80_bit_long_double.h

## Purpose
Provides the specialized square root implementation for x86 80-bit `long double` when `LIBC_TYPES_LONG_DOUBLE_IS_X86_FLOAT80` is enabled.

## Important APIs/Data Structures
The file declares and conditionally defines `fputil::x86::sqrt(long double)`. It uses `FPBits<long double>`, explicit exponent and implicit-bit handling, `quick_get_round`, storage masks, and a local `normalize` helper.

## Control Flow
The function returns input unchanged for positive infinity, zeros, and NaNs, returns quiet NaN for negative inputs, normalizes pseudo/subnormal representations, forces an even exponent, and computes the root mantissa via shift-and-add. It then performs an extra iteration for round-bit/residue information, appends the exponent, applies FE_TONEAREST and FE_UPWARD rounding adjustments, and constructs the output `FPBits`.

## Dependencies
It depends on `FPBits`, `FEnvImpl`, `rounding_mode`, `uint128`, bit helpers, common/config macros, and x86 float80 type macros.

## Integration Points
`generic/sqrt.h` calls this specialization through `internal::SpecialLongDouble` when both input and output are x86 float80 long double. It preserves the special explicit integer bit representation of x87 extended precision.

## Risks
Only nearest and upward rounding paths have explicit increments; downward and toward-zero rely on truncation. Correct handling of pseudo-subnormal and explicit implicit-bit encodings is subtle. Invalid exception signaling for negative inputs is not explicit in this file.

## Test/Build Signals
Builds must define x86 float80 long double to compile the implementation branch. Tests should focus on pseudo-subnormal normalization, exponent parity, rounding-mode-specific results, signed zeros, negative inputs, NaNs, infinity, and boundaries where the mantissa increment carries.
