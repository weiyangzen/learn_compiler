# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/subvti3_test.c

## Purpose
This file tests the signed 128-bit checked subtraction builtin `__subvti3` when compiler-rt is built with 128-bit integer support. It confirms correct non-overflowing results near signed 128-bit limits.

## Important APIs/Data Structures
The tested API is `COMPILER_RT_ABI ti_int __subvti3(ti_int a, ti_int b)`. `ti_int`, `twords`, and `make_ti` come from `int_lib.h`. The helper `test__subvti3` compares the builtin result with `a - b` and, on mismatch, decomposes operands and results into high/low 64-bit words for diagnostics.

## Control Flow
All substantive code is guarded by `CRT_HAS_128BIT`, and lit also declares `REQUIRES: int128`. `main` comments out overflow cases that should abort, then runs non-overflowing boundary tests around the minimum signed 128-bit value and maximum signed 128-bit value. Unsupported builds print `skipped`.

## Dependencies
The file depends on compiler support for 128-bit integers, `int_lib.h`, `<stdio.h>`, `<stdlib.h>`, `%librt`, and the lit feature `librt_has_subvti3`.

## Integration Points
It integrates with the same checked-subtraction family as `subvsi3_test.c` and `subvdi3_test.c`, but uses compiler-rt's word-splitting helpers for readable 128-bit diagnostics. The lit feature and C preprocessor guard both prevent unsupported configurations from trying to compile or execute the 128-bit path.

## Risks
The active expected expression must remain non-overflowing to avoid undefined behavior. The abort-on-overflow contract is visible only as commented test calls. The diagnostic string references `test__subvsi3`, another copy-paste artifact that could slow debugging.

## Test/Build Signals
Supported 128-bit configurations return `0` if all cases match. Mismatches print full 128-bit hex operands, actual result, and expected result. Non-128-bit builds print `skipped` and return success.
