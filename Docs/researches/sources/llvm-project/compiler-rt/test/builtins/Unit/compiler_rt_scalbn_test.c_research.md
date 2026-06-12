# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/compiler_rt_scalbn_test.c

## Purpose
This double-precision test compares `__compiler_rt_scalbn` with libc `scalbn`, including extreme exponent arguments and selected rounding modes.

## Important APIs/Data Structures
`DOUBLE_PRECISION` selects `fp_t` and bit-representation helpers from `fp_lib.h`. `cases[]` includes NaNs, infinities, signed zeros, finite values, true minimum, normal limits, and subnormal-adjacent values. `iterate_cases()` applies many exponent values to each case.

## Control Flow
`main()` first tests the default rounding environment. On supported ARM/AArch64-with-FP and x86 targets it also runs under `FE_UPWARD`, `FE_DOWNWARD`, `FE_TOWARDZERO`, and `FE_TONEAREST`, with Windows and newlib exclusions for nonmatching libc behavior. Each comparison uses exact representation equality except that all NaNs are equivalent.

## Dependencies
Dependencies include `<fenv.h>`, `<float.h>`, `<limits.h>`, `<math.h>`, `<stdio.h>`, `fp_lib.h`, libc `scalbn`, and platform rounding-mode support.

## Integration Points
The file links `%librt` and checks compiler-rt's helper against libc across default and platform-gated rounding modes.

## Risks
Behavior is sensitive to libc rounding and underflow/overflow semantics. VE targets skip subnormal inputs. The preprocessor condition for rounding-mode support depends on target macros and can change coverage.

## Test/Build Signals
Success exits `0`. Failures include the rounding mode label, input representation, exponent, compiler-rt result, and libc result.
