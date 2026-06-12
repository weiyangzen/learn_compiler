# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/compiler_rt_scalbnf_test.c

## Purpose
This single-precision test compares `__compiler_rt_scalbnf` with libc `scalbnf` across representative values, extreme exponents, and selected rounding modes.

## Important APIs/Data Structures
`SINGLE_PRECISION` selects `fp_t` and representation helpers. `cases[]` covers NaNs, infinities, signed zeros, finite values, `FLT_TRUE_MIN`, `FLT_MIN`, `FLT_MAX`, and subnormal-adjacent constants. `iterate_cases()` applies small exponent shifts plus large positive/negative and `INT_MIN`/`INT_MAX`.

## Control Flow
`main()` runs default-mode cases first. On supported ARM/AArch64-with-FP and x86 targets it optionally changes rounding modes and repeats the same cases, excluding Windows and newlib for known libc mismatch reasons.

## Dependencies
Dependencies are `<fenv.h>`, `<float.h>`, `<limits.h>`, `<math.h>`, `<stdio.h>`, `fp_lib.h`, and libc `scalbnf`.

## Integration Points
The test links `%librt` and compares compiler-rt's single-precision scaling helper directly against the platform math library.

## Risks
Rounding-mode behavior is platform and libc sensitive. The helper skips subnormal inputs on VE. Exact representation comparison means sign of zero and overflow/underflow rounding are intentionally strict.

## Test/Build Signals
Success exits `0`. Failures print the mode, input bits, exponent, compiler-rt result bits, and libc result bits.
