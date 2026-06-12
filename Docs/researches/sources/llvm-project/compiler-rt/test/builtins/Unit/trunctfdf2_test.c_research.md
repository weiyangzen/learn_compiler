# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/trunctfdf2_test.c

## Purpose
This file tests the quad-precision-to-double conversion builtin `__trunctfdf2` when `long double` is IEEE binary128. It validates special values, representative finite rounding, overflow to infinity, and very small normal/subnormal-scale output.

## Important APIs/Data Structures
The tested API is `COMPILER_RT_ABI double __trunctfdf2(long double a)`. `test__trunctfdf2(long double a, uint64_t expected)` calls the builtin and compares the returned double with `compareResultD` against an exact 64-bit representation. `fp_test.h` supplies binary128 constructors and `fromRep64`.

## Control Flow
All test logic is guarded by `__LDBL_MANT_DIG__ == 113`. `main` checks quiet NaN, a NaN with payload, infinity, zero, two finite literals that require narrowing, one huge exponent that should overflow to double infinity, and one tiny exponent that should produce a specific double representation. Other long-double formats print `skipped`.

## Dependencies
The file includes `int_lib.h`, `<stdio.h>`, and conditionally `fp_test.h`. It depends on `%librt` exporting `__trunctfdf2` and on lit feature `librt_has_trunctfdf2`. `assumption_1` asserts that `long double` is stored in 128 bits in the active path.

## Integration Points
This test participates in compiler-rt's quad conversion matrix alongside `trunctfsf2_test.c`, `trunctfhf2_test.c`, and `trunctfxf2_test.c`. The source-level format guard prevents accidental execution on x87-style `long double` targets.

## Risks
Coverage is conditional and skips common non-binary128 long-double configurations. Expected encodings include NaN payload behavior and exact rounding, so target or implementation changes in those areas may break the test.

## Test/Build Signals
Enabled configurations return `0` only after all exact representation comparisons pass. Failures print the input, actual double, and expected double. Unsupported formats print `skipped`.
