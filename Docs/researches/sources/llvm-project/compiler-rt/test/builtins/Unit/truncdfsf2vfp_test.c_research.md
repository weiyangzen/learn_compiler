# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/truncdfsf2vfp_test.c

## Purpose
This file tests the ARM VFP double-to-float conversion builtin `__truncdfsf2vfp`. It compares the builtin result to a native C narrowing conversion for a small set of ordinary finite values.

## Important APIs/Data Structures
The tested API is `COMPILER_RT_ABI float __truncdfsf2vfp(double a)`. The helper `test__truncdfsf2vfp(double a)` calls the builtin, computes `float expected = a`, compares numeric equality, and prints a diagnostic on mismatch. There are no custom data structures.

## Control Flow
The helper and test cases are enabled only for `defined(__arm__) && defined(__ARM_FP) && (__ARM_FP & 0x8)`, requiring ARM double-precision VFP support. `main` tests `0.0`, `1.0`, `-1.0`, pi, and `123.456`. Unsupported targets print `skipped`.

## Dependencies
The file includes `int_lib.h`, `<stdio.h>`, `<stdlib.h>`, and `<math.h>`. Runtime linkage is through `%librt`, and lit requires `librt_has_truncdfsf2vfp`.

## Integration Points
This source is part of the ARM VFP-specific builtins tests. Its preprocessor guard ensures that even if the file is compiled in a broader test matrix, only ARM VFP-capable configurations exercise the VFP builtin.

## Risks
Coverage is limited to normal finite values and numeric equality. The test does not validate exact bit representations for NaNs, infinities, signed zeros, overflow, or subnormal rounding. A misconfigured non-ARM run can pass via the skip path without testing the symbol.

## Test/Build Signals
Supported targets should execute all five conversions and return `0`. A mismatch prints the input, actual result, and expected result. Unsupported targets print `skipped` and return success.
