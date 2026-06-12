# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/negsf2vfp_test.c

## Purpose
This unit test validates `__negsf2vfp`, the ARM VFP single-precision negation wrapper. It checks the ARM VFP entry point against ordinary C `float` negation for a small set of representative values.

## Important APIs/Data Structures
- Tested builtin: `__negsf2vfp` over `float` operands.
- `test___negsf2vfp` computes the builtin result and compares it with native C arithmetic.
- Inputs include finite values and, where relevant, simple sign/zero cases.
- Helper function(s): `__negsf2vfp`, `main`, `test__negsf2vfp`.

## Control Flow
`main` executes the helper cases only when `defined(__arm__) && defined(__ARM_FP) && (__ARM_FP & 0x4)` is true. The helper prints a mismatch diagnostic and returns nonzero when the VFP symbol diverges from the C expression.

## Dependencies
Includes are `"int_lib.h"`, `<stdio.h>`, `<stdlib.h>`, `<math.h>`. The source depends on `int_lib.h` for `COMPILER_RT_ABI` in the arithmetic wrappers and uses `%librt` for the runtime symbol.

## Integration Points
The file tests the ARM VFP ABI symbol rather than the generic software implementation. It is part of the architecture-specific builtins tests selected by target macros.

## Risks
The test matrix is intentionally small, so it is best at catching linkage/ABI and basic semantic regressions, not exhaustive IEEE edge cases. Non-ARM builds compile a no-op successful test, so lit feature coverage must be interpreted with target context.

## Test/Build Signals
- Lit command(s): `%clang_builtins %s %librt -o %t && %run %t`.
- Required feature(s): `librt_has_negsf2vfp`.
- Compile-time guards include `defined(__arm__) && defined(__ARM_FP) && (__ARM_FP & 0x4)`, `defined(__arm__) && defined(__ARM_FP) && (__ARM_FP & 0x4)`.
