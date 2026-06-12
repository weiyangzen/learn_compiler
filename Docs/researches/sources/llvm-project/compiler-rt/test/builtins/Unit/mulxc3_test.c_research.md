# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/mulxc3_test.c

## Purpose
This unit test validates `__mulxc3`, the compiler-rt builtin for extended long-double complex multiplication. It exercises the C99 complex multiplication rules across zero, finite nonzero values, infinities, NaNs, and mixed nonzero-NaN classifications.

## Important APIs/Data Structures
- Tested builtin: `__mulxc3` returning `long double _Complex`.
- Scalar element type: `long double`.
- `enum {zero, non_zero, inf, NaN, non_zero_nan}` classifies complex results by real/imaginary special values.
- `classify` and `test___mulxc3` drive the oracle; the `x[][2]` table supplies representative real/imaginary input pairs.
- Helper function(s): `__mulxc3`, `classify`, `main`, `test__mulxc3`.

## Control Flow
`main` iterates combinations from the `x` table and calls `test___mulxc3`. The helper constructs complex dividend/divisor values, calls the builtin, classifies the result, and checks expected category transitions for every input class pairing. Finite nonzero products are also compared with the source-level complex multiplication formula. The source excludes `_ARCH_PPC`, reflecting platform-specific long-double behavior.

## Dependencies
Includes are `"int_lib.h"`, `<math.h>`, `<complex.h>`, `<stdio.h>`. These tests require C99 complex support and math-library functions such as `isinf`, `isnan`, `creal`, `cimag`, and magnitude helpers, with `%librt` supplying the builtin.

## Integration Points
The file validates the complex multiply runtime entry point used by compiler lowering of complex arithmetic. It is tied to lit feature selection such as `c99-complex` or quad-precision runtime support.

## Risks
Complex NaN/inf classification is intentionally categorical, so payload and sign details are not checked. Long double and quad variants are particularly target-sensitive because the ABI type and libm support vary by architecture.

## Test/Build Signals
- Lit command(s): `%clang_builtins %s %librt -lm -o %t && %run %t`.
- Required feature(s): `librt_has_mulxc3`, `x86-target-arch`, `c99-complex`.
- Unsupported marker(s): `target=powerpc64{{.*}}`, `target=mips{{.*}}`.
- Compile-time guards include `!_ARCH_PPC`, `!_ARCH_PPC`.
