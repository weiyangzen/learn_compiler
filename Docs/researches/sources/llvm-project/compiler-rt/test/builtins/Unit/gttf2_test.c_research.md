# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/gttf2_test.c

## Purpose
This unit test validates `__gttf2`, a compiler-rt quad-precision comparison builtin for `long double` targets where `long double` is the 128-bit IEEE format. It checks greater-than comparison result for quad long double; NaN and equality are accepted as non-positive.

## Important APIs/Data Structures
- Tested builtin: `__gttf2(long double a, long double b)`.
- `enum EXPECTED_RESULT`, `compareResultCMP`, `expectedStr`, and `makeQNaN128` come from `fp_test.h`.
- `char assumption_1` statically asserts that `long double` occupies 128 bits in the enabled path.
- Helper function(s): `__gttf2`, `main`, `test__gttf2`.

## Control Flow
The helper calls `__gttf2`, normalizes the returned integer with `compareResultCMP`, and prints a formatted long-double diagnostic if the sign/category is wrong. `main` covers NaN, less-than by exponent/mantissa/sign, equality, and greater-than by exponent/mantissa/sign. Unsupported non-LP64 or non-113-bit-mantissa targets print `skipped` and return success.

## Dependencies
Includes are `<stdio.h>`, `"fp_test.h"`. The test uses `fp_test.h` for comparison classification and NaN construction, and `%librt` supplies the compiler-rt implementation.

## Integration Points
These comparison tests share the `librt_has_comparetf2` feature gate and collectively validate the family of `*tf2` comparison entry points. They are sensitive to the ABI choice that maps C `long double` to IEEE binary128.

## Risks
The source deliberately checks only the sign relation of the integer result, not a unique numeric return value. That matches ABI contracts but can miss implementation differences that preserve sign while changing exact codes. On platforms where `long double` is 80-bit or IBM double-double, the executable reports a skip instead of testing the symbol.

## Test/Build Signals
- Lit command(s): `%clang_builtins %s %librt -o %t && %run %t`.
- Required feature(s): `librt_has_comparetf2`.
- Compile-time guards include `__LP64__ && __LDBL_MANT_DIG__ == 113`, `__LP64__ && __LDBL_MANT_DIG__ == 113`.
