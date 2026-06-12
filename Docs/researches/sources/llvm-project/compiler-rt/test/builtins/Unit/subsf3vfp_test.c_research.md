# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/subsf3vfp_test.c

## Purpose
This file validates the ARM VFP single-precision subtraction builtin `__subsf3vfp`. It checks that the runtime helper agrees with native C `float` subtraction for a compact set of representative operands. The lit requirement is `librt_has_subsf3vfp`.

## Important APIs/Data Structures
The tested API is `COMPILER_RT_ABI float __subsf3vfp(float a, float b)`. The local helper `test__subsf3vfp(float a, float b)` calls the builtin, computes `expected = a - b`, prints a diagnostic on mismatch, and returns a boolean failure code. There are no persistent data structures.

## Control Flow
The builtin declaration is visible unconditionally, but the test helper and active test cases are gated by `defined(__arm__) && defined(__ARM_FP) && (__ARM_FP & 0x4)`, requiring ARM single-precision VFP support. `main` executes four cases when enabled and otherwise prints `skipped`.

## Dependencies
The file includes `int_lib.h` for compiler-rt ABI decoration and standard `<stdio.h>`, `<stdlib.h>`, and `<math.h>`. Runtime linkage comes through `%librt` in the lit command.

## Integration Points
This is part of the compiler-rt builtins unit suite and uses the common lit pattern `%clang_builtins %s %librt -o %t && %run %t`. The source-level architecture guard complements lit feature discovery so the same test source can be compiled in broader configurations.

## Risks
The test is intentionally shallow: it does not inspect raw float representations, special NaN behavior, rounding mode effects, or exception flags. The skip branch can hide missing execution if lit configuration incorrectly marks the feature available on a non-ARM or non-VFP target.

## Test/Build Signals
Supported targets should run all cases and return `0`. A failure prints `error in test__subsf3vfp(...)` with actual and expected decimal values. Unsupported targets return success after printing `skipped`.
