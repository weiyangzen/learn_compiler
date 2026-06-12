# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/subvsi3_test.c

## Purpose
This file verifies normal, non-overflowing behavior of the signed 32-bit checked subtraction builtin `__subvsi3`. The builtin contract is `a - b` with an abort on signed overflow.

## Important APIs/Data Structures
The external API is `COMPILER_RT_ABI si_int __subvsi3(si_int a, si_int b)`. The helper `test__subvsi3(si_int a, si_int b)` invokes the builtin, computes a C expected result for the same operands, emits a formatted mismatch, and returns a boolean failure value. `si_int` and `COMPILER_RT_ABI` are supplied by `int_lib.h`.

## Control Flow
`main` documents several overflow inputs as commented-out calls. Active tests exercise signed minimum and maximum boundaries without crossing into overflow: minimum minus `-1`, minimum minus zero, `-1` minus minimum, maximum-related finite subtractions, and zero/negative operands against maximum. Each case returns immediately on failure.

## Dependencies
The file includes `int_lib.h`, `<stdio.h>`, and `<stdlib.h>`. The lit command links against `%librt`, and the test is gated by `REQUIRES: librt_has_subvsi3`.

## Integration Points
The source integrates with compiler-rt's common builtins unit-test harness through `%clang_builtins` and `%run`. It is a close 32-bit counterpart to the 64-bit and 128-bit checked subtraction tests.

## Risks
Because signed overflow in the test expression would be undefined, any future active cases must remain non-overflowing. The commented abort cases are useful documentation but do not prove the abort path. Numeric constants such as `0x80000000` rely on compiler interpretation consistent with the intended `si_int` boundary.

## Test/Build Signals
The run succeeds with exit code `0`. Any incorrect result prints `error in test__subvsi3(...)` and exits nonzero through `main`.
