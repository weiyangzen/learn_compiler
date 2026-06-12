# Research: sources/llvm-project/libc/src/__support/math/hypotf16.h

## Purpose
`sources/llvm-project/libc/src/__support/math/hypotf16.h` implements `math::hypotf16(float16 x, float16 y)`, computing `sqrt(x*x + y*y)` for half precision while using float intermediates for accuracy and performance. The implementation is tuned for targets where generic float16 operations or conversions may not be correctly rounded in all modes.

## Important APIs/Data Structures
- Exported API: `LIBC_INLINE float16 hypotf16(float16 x, float16 y)`.
- Uses `fputil::FPBits<float16>` to order operands by absolute value and classify NaN/infinity cases.
- Uses `fputil::FPBits<float>`, `fputil::cast`, `fputil::multiply_add`, and `fputil::sqrt<float>` for the float intermediate path.
- Uses `fputil::raise_except_if_required(FE_INVALID)` for signaling NaNs and `fputil::clear_except_if_required(FE_INEXACT)` when correction proves an exact rounded result.

## Control Flow
The function strips signs and orders operands so `a >= b` by magnitude. If the larger operand is inf or NaN, it quiets signaling NaNs with `FE_INVALID`, returns infinity when either input is infinite, and otherwise returns the NaN value. Finite values are cast to float. If the magnitudes are far apart, it returns `a + b` cast back to float16 because the smaller term cannot affect the half-precision result. Otherwise it forms exact float squares, uses FMA to add the second square, takes a float square root, and inspects sticky-bit patterns. Hard-to-round cases compute an error term and adjust the float result bits up or down before casting to float16.

## Dependencies
This header depends on FPUtil environment, bit, cast, multiply-add, and sqrt helpers plus common optimization/type macros. It does not delegate to the generic `fputil::hypot<float16>` path; instead it keeps a local fast algorithm specialized to float16 rounding constraints.

## Integration Points
The header is the LLVM libc support implementation for the float16 `hypot` entry point. It integrates with target-specific float16 type support, FP exception handling, and the shared FPUtil casting/sqrt primitives. The comments explicitly tie it to targets where emulated float-to-float16 conversion affects the choice between this implementation and generic hypot.

## Risks
The bit thresholds for magnitude separation and sticky-bit correction are the main correctness risks. Incorrect classification can mishandle signaling NaNs or infinities, and incorrect correction can produce one-ulp errors in half precision. Because the algorithm clears `FE_INEXACT` in an exact-result subcase, exception-state behavior should be tested alongside numeric output.

## Test/Build Signals
Build tests should cover configurations with float16 support enabled. Numeric tests should compare against a high-precision reference for normal, subnormal, very uneven, equal, zero, infinite, quiet NaN, and signaling NaN inputs. Hard-to-round cases near half-precision boundaries are important because the implementation contains explicit bit-level correction logic.
