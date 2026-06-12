# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/mulsc3_test.c

## Purpose
This unit test validates `__mulsc3`, the compiler-rt builtin for single-precision complex multiplication. It exercises the C99 complex multiplication rules across zero, finite nonzero values, infinities, NaNs, and mixed nonzero-NaN classifications.

## Important APIs/Data Structures
- Tested builtin: `__mulsc3` returning `float _Complex`.
- Scalar element type: `float`.
- `enum {zero, non_zero, inf, NaN, non_zero_nan}` classifies complex results by real/imaginary special values.
- `classify` and `test___mulsc3` drive the oracle; the `x[][2]` table supplies representative real/imaginary input pairs.
- Helper function(s): `__mulsc3`, `classify`, `main`, `test__mulsc3`.

## Control Flow
`main` iterates combinations from the `x` table and calls `test___mulsc3`. The helper constructs complex dividend/divisor values, calls the builtin, classifies the result, and checks expected category transitions for every input class pairing. Finite nonzero products are also compared with the source-level complex multiplication formula.

## Dependencies
Includes are `"int_lib.h"`, `<math.h>`, `<complex.h>`, `<stdio.h>`. These tests require C99 complex support and math-library functions such as `isinf`, `isnan`, `creal`, `cimag`, and magnitude helpers, with `%librt` supplying the builtin.

## Integration Points
The file validates the complex multiply runtime entry point used by compiler lowering of complex arithmetic. It is tied to lit feature selection such as `c99-complex` or quad-precision runtime support.

## Risks
Complex NaN/inf classification is intentionally categorical, so payload and sign details are not checked. Long double and quad variants are particularly target-sensitive because the ABI type and libm support vary by architecture.

## Test/Build Signals
- Lit command(s): `%clang_builtins %s %librt -lm -o %t && %run %t`.
- Required feature(s): `librt_has_mulsc3`, `c99-complex`.
