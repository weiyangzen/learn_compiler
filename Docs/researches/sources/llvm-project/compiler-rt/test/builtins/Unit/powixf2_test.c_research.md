# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/powixf2_test.c

## Purpose
This file tests `__powixf2`, the compiler-rt integer-power builtin for x87-style extended `long double`. It focuses on the same mathematical and IEEE-754 edge cases as the other `powi` tests, while limiting execution to x86-like targets where the extended-precision ABI is relevant.

## Important APIs/Data Structures
- `COMPILER_RT_ABI long double __powixf2(long double a, int b)`: external builtin under test.
- `test__powixf2(long double a, int b, long double expected)`: helper for value and sign-bit verification.
- `_ARCH_PPC`: local preprocessor guard used to avoid compiling the substantive test path on PowerPC.
- Lit requirements include `librt_has_powixf2` and `x86-target-arch`.

## Control Flow
The builtin declaration and helper are excluded when `_ARCH_PPC` is defined. In `main`, supported builds execute a long linear sequence of assertions covering exponent zero, positive and negative exponents for zeros and infinities, exponent extremes, and finite powers of positive and negative two. Unsupported local preprocessor paths print `skipped` and return success.

## Dependencies
- Lit command: `%clang_builtins %s %librt -o %t && %run %t`.
- `REQUIRES: x86-target-arch` and `UNSUPPORTED: target=powerpc64{{.*}}` constrain the test to the intended ABI family.
- `int_lib.h`, `<math.h>`, and `<stdio.h>` provide ABI declarations, math constants/sign checks, and diagnostics.

## Integration Points
The test validates the extended-precision `powi` builtin that Clang/runtime configurations may use for `long double` on x86. It complements `powitf2_test.c`, which is for quad-precision `long double`, and avoids conflating PowerPC long-double formats with x87 extended precision.

## Risks
- There are two layers of target gating, lit-level and preprocessor-level; if they drift, the test may skip rather than exercise the runtime.
- The result checks depend on exact representability of the chosen powers and reciprocals.
- Correct handling of `INT_MIN` remains a risk point because implementations that negate the exponent directly can overflow.

## Test/Build Signals
The normal pass signal is a built executable that exits with status zero. Mismatches print `error in __powixf2(...)`; preprocessor-skipped builds print `skipped`.
