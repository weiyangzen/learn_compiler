# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/multf3_test.c

## Purpose
This unit test validates `__multf3`, the compiler-rt builtin for quad-precision long double multiplication. It covers 128-bit long double values, including zeros, subnormals, normals, overflow to infinity, signed results, and NaN propagation.

## Important APIs/Data Structures
- Tested builtin: `__multf3`.
- Floating type: `long double`.
- `fp_test.h` helpers convert between bit representations and floating values.
- `test___multf3` records the source line for precise diagnostics on failing table entries.
- Helper function(s): `__multf3`, `main`, `test__multf3`.

## Control Flow
`main` accumulates failure status across a large list of representative multiplication cases rather than stopping at the first mismatch. The test is enabled only when `__LDBL_MANT_DIG__ == 113` and validates selected quad-precision finite and special products using `compareResultF128`.

## Dependencies
Includes are `<stdio.h>`, `"int_lib.h"`, `"fp_test.h"`. The source relies on compiler-rt ABI declarations from `int_lib.h` where present and links `%librt` for the builtin implementation.

## Integration Points
This file is direct coverage for compiler-rt floating multiply helpers that Clang/LLVM may emit for targets without hardware support or for ABI-required soft-float calls.

## Risks
Floating multiplication tests are highly sensitive to IEEE representation, rounding, and NaN policy. The generic path permits any NaN for canonical expected NaN values, while ARM-specific exact mode intentionally narrows that tolerance.

## Test/Build Signals
- Lit command(s): `%clang_builtins %s %librt -o %t && %run %t`.
- Required feature(s): `librt_has_multf3`.
- Compile-time guards include `__LDBL_MANT_DIG__ == 113`, `__LDBL_MANT_DIG__ == 113`.
