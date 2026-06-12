# Research: sources/llvm-project/libc/test/src/math/sincos_test.cpp

## Purpose
This file tests LLVM libc's double-precision `sincos` pair function by validating both output pointers against MPFR `sin` and `cos`. It targets hard range-reduction inputs and sampled double values.

## Important APIs/Data Structures
- `LIBC_NAMESPACE::sincos(double, double *, double *)` writes sine and cosine results through pointers.
- `ASSERT_SINCOS_MATCH_ALL_ROUNDING(input)` wraps the four MPFR rounding-mode checks.
- `FPBits<double>` drives raw-bit sampling in the range test.
- `TOLERANCE` follows `LIBC_MATH_HAS_SKIP_ACCURATE_PASS`, adding one ULP in relaxed builds.

## Control Flow
`TrickyInputs` walks a fixed array of difficult double literals and invokes the macro for each value. The macro forces nearest, upward, downward, and toward-zero modes when supported, calls `sincos`, and compares both stored outputs. `InDoubleRange` samples from `0x1.0p-50` to `0x1.0p200`, skips NaNs and infinities, and runs the same all-rounding validation.

## Dependencies
The file includes `src/math/sincos.h`, `FPBits`, optimization macros, the unit-test framework, `FPMatcher`, and MPFR utilities. The macro depends on MPFR operation IDs `Sin` and `Cos`.

## Integration Points
This test covers the combined sin/cos API rather than independent `sin` and `cos` calls. It verifies pointer output behavior and shared range-reduction paths used by `sincos` implementations.

## Risks
The macro repeats local variable names and namespaces, so edits must preserve macro hygiene. It verifies numerical output but not pointer aliasing or null-pointer behavior. The range test is sampled, not exhaustive, and large-argument failures may still be sparse.

## Test/Build Signals
Passing indicates both `sincos` outputs match MPFR for selected difficult and sampled double inputs in all supported rounding modes. Failures distinguish sine and cosine comparisons, making shared argument reduction and per-output polynomial errors visible.
