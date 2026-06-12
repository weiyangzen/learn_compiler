# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/subtf3_test.c

## Purpose
This file tests the quad-precision subtraction builtin `__subtf3` when `long double` has a 113-bit mantissa. It covers NaN, infinity, a finite subtraction case, and rounding-mode-sensitive subtraction on selected architectures.

## Important APIs/Data Structures
The external API is `COMPILER_RT_ABI long double __subtf3(long double a, long double b)`. The helper `test__subtf3` calls the builtin and validates the result with `compareResultF128` against a high/low 128-bit expected representation. `fp_test.h` supplies `makeQNaN128`, `makeNaN128`, `makeInf128`, `fromRep128`, and comparison utilities. `assumption_1` statically checks that `long double` occupies 128 bits in the active path.

## Control Flow
All meaningful test code is guarded by `__LDBL_MANT_DIG__ == 113`. `main` first checks quiet NaN, signaling/other NaN, infinity, and one finite subtraction. A second block runs only on architectures where rounding-mode testing is supported, sets `FE_UPWARD`, `FE_DOWNWARD`, `FE_TOWARDZERO`, and `FE_TONEAREST`, and checks distinct low-bit results for `1234.02L - 0.01L`. Unsupported long-double formats print `skipped`.

## Dependencies
The file includes `<fenv.h>` for rounding modes, `<stdio.h>`, `int_lib.h`, and `fp_test.h`. It depends on the compiler/runtime supporting IEEE quad-precision `long double` and on `%librt` exporting `__subtf3`.

## Integration Points
Lit builds and executes the file with `%clang_builtins` and `%librt`, gated by `librt_has_subtf3`. It integrates with architecture-specific floating environment behavior through preprocessor checks for ARM, AArch64, x86, and LoongArch floating-point availability.

## Risks
Rounding mode tests can be sensitive to target floating environment support and compiler assumptions about floating-point contraction or environment access. The file skips entirely when `long double` is not IEEE binary128, so coverage is configuration-dependent.

## Test/Build Signals
Failures print operands, actual result, and expected result as `long double` values. The test returns nonzero on the first failed case and returns `0` after all enabled cases pass or after an intentional skip.
