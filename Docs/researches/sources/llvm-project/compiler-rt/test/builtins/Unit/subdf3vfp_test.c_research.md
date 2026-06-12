# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/subdf3vfp_test.c

## Purpose
This file tests the ARM VFP double-precision subtraction builtin `__subdf3vfp`. It is a small smoke test that compares the builtin result with the C expression `a - b` for representative values. The lit feature gate is `librt_has_subdf3vfp`.

## Important APIs/Data Structures
The external API is `COMPILER_RT_ABI double __subdf3vfp(double a, double b)`. The helper `test__subdf3vfp(double a, double b)` computes `actual` from the builtin and `expected` from native C double subtraction, then reports mismatches with `%f` formatting. No custom data structures are introduced.

## Control Flow
Compilation of the declaration and helper is guarded by `defined(__arm__) && defined(__ARM_FP) && (__ARM_FP & 0x8)`, which requires ARM code generation with double-precision VFP support. `main` runs four cases under the same condition: `1.0 - 1.0`, a positive finite pair, a negative finite pair, and signed-zero subtraction. Unsupported targets print `skipped` and return success.

## Dependencies
The file includes `int_lib.h` for `COMPILER_RT_ABI` and standard headers `<stdio.h>`, `<stdlib.h>`, and `<math.h>`. The actual builtin implementation is supplied by `%librt` during the lit build.

## Integration Points
The test integrates with lit through `%clang_builtins`, `%librt`, and `%run`. It is target-specific at two layers: lit requires `librt_has_subdf3vfp`, and the C source itself only exercises the builtin when the compiler predefines ARM VFP double support.

## Risks
The comparison is numeric equality rather than representation equality, so it does not deeply validate NaN payloads, exception flags, or signed-zero encodings beyond what `actual != expected` observes. The skip path means the file can pass on unsupported targets without exercising the symbol.

## Test/Build Signals
On supported ARM VFP double targets, any mismatch prints the operands, actual result, and expected result, then exits nonzero. On other targets, `skipped` is expected output and the process returns `0`.
