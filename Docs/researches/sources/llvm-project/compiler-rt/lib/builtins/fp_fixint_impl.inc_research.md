# Research: sources/llvm-project/compiler-rt/lib/builtins/fp_fixint_impl.inc

## Purpose
Generic floating-point to signed integer conversion helper for compiler-rt fixed-point libcalls.

## Important APIs/Data Structures
Defines static inline `__fixint(fp_t a)` using including-file typedefs `fixint_t` and `fixuint_t` plus `fp_lib.h` representation helpers (`toRep`, `absMask`, `signBit`, `significandBits`, `exponentBias`, `significandMask`, `implicitBit`).

## Control Flow
It extracts sign, unbiased exponent, and significand. Negative exponents truncate to zero. Exponents at or beyond the destination integer width saturate to signed min/max. In-range values are shifted right or left depending on the relationship between exponent and significand precision, then sign is applied.

## Dependencies
Includes `fp_lib.h`; transitively depends on `int_lib.h`, `int_math.h`, and `int_types.h` through that header. The concrete wrapper must define the fixed integer types and precision mode.

## Integration Points
Included by concrete `fix*` builtins that expose ABI symbols. It converts using compiler-rt's internal soft-float representation rather than libc conversion routines.

## Risks
Saturation behavior for overflow is part of this implementation contract and must match compiler-rt expectations for out-of-range casts. NaN/Inf enter through exponent logic and saturate rather than trapping. Shift counts depend on earlier exponent bounds.

## Test/Build Signals
Builds only when included with a valid `fp_t` precision and integer typedefs. Tests should cover signs, fractions truncating toward zero, boundary values near integer min/max, overflow saturation, NaN, and infinity.
