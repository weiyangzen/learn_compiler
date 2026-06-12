# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/ledf2vfp_test.c

## Purpose
This unit test validates `__ledf2vfp`, the ARM VFP double-precision less-or-equal comparison helper. It checks that the ARM VFP-specific comparison entry point returns the same relational truth expected from native `double` comparisons, including NaN behavior.

## Important APIs/Data Structures
- Tested builtin: `__ledf2vfp(double a, double b)` returning `int`.
- `test___ledf2vfp` compares builtin output with the source-level relational expression used by this test family.
- Inputs include ordinary numbers and `NAN` from `<math.h>`.
- Helper function(s): `__ledf2vfp`, `main`, `test__ledf2vfp`.

## Control Flow
The test helper calls `__ledf2vfp` and compares the result to the expected boolean/comparison outcome. `main` only executes the cases under `defined(__arm__) && defined(__ARM_FP) && (__ARM_FP & 0x8)`; otherwise the program returns success without testing the ARM-specific symbol.

## Dependencies
Includes are `<stdlib.h>`, `<stdint.h>`, `<stdio.h>`, `<math.h>`. The test relies on ARM target predefines and links `%librt` for the VFP builtin implementation.

## Integration Points
This file belongs to the ARM VFP builtin coverage layer. It verifies the assembly/ABI-facing VFP comparison symbol separately from the generic software comparison builtins.

## Risks
Coverage is target-gated and silent on non-ARM or ARM configurations without the required FP capability bit. NaN comparison behavior can be subtle because the tests use C library `NAN` and source comparison semantics as the oracle.

## Test/Build Signals
- Lit command(s): `%clang_builtins %s %librt -o %t && %run %t`.
- Required feature(s): `librt_has_ledf2vfp`.
- Compile-time guards include `defined(__arm__) && defined(__ARM_FP) && (__ARM_FP & 0x8)`, `defined(__arm__) && defined(__ARM_FP) && (__ARM_FP & 0x8)`.
