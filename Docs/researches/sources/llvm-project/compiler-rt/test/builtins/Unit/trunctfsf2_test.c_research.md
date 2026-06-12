# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/trunctfsf2_test.c

## Purpose
This file tests the quad-precision-to-float conversion builtin `__trunctfsf2` when `long double` is IEEE binary128. It verifies special values, finite rounding, overflow to infinity, and underflow to zero.

## Important APIs/Data Structures
The external API is `COMPILER_RT_ABI float __trunctfsf2(long double a)`. The helper `test__trunctfsf2(long double a, uint32_t expected)` calls the builtin and compares with `compareResultF` against an exact 32-bit float representation. `fp_test.h` provides binary128 special-value constructors and `fromRep32`.

## Control Flow
The file's active code is guarded by `__LDBL_MANT_DIG__ == 113`. `main` checks quiet NaN, NaN payload narrowing, infinity, zero, two finite literals, a huge exponent that should become float infinity, and a tiny exponent that should become zero. Unsupported long-double formats print `skipped`.

## Dependencies
The file includes `int_lib.h`, `<stdio.h>`, and conditionally `fp_test.h`. Runtime linkage is through `%librt`, and lit requires `librt_has_trunctfsf2`. A static assertion checks that `long double` storage is 128 bits.

## Integration Points
This test is part of the compiler-rt binary128 conversion group and parallels `trunctfdf2_test.c` with a 32-bit destination format. It uses the shared fp-test representation comparison contract.

## Risks
The test is inactive on platforms where `long double` is not binary128. Expected float encodings include NaN payload handling, exact rounding, overflow, and underflow outcomes, so implementation policy changes can surface here.

## Test/Build Signals
Enabled runs return `0` after all comparisons pass. On failure, the diagnostic prints the input, actual float, and expected float. Unsupported formats print `skipped` and return success.
