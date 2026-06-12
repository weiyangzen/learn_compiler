# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/ucmpti2_test.c

## Purpose
This file tests the unsigned 128-bit comparison builtin `__ucmpti2` when compiler-rt has 128-bit integer support. It uses the return convention `0` for less-than, `1` for equality, and `2` for greater-than.

## Important APIs/Data Structures
The external API is `COMPILER_RT_ABI si_int __ucmpti2(tu_int a, tu_int b)`. The helper `test__ucmpti2` calls the builtin and prints high/low 64-bit words for both operands on mismatch. `tu_int`, `utwords`, and `make_tu` are supplied by `int_lib.h`.

## Control Flow
All substantive logic is guarded by `CRT_HAS_128BIT`, with lit also requiring `int128`. `main` begins with equality checks over small and 64-bit-scale values, then verifies less-than and greater-than relationships using low and high word differences. Additional `make_tu` cases cross the 64-bit boundary, test the top unsigned bit, and compare all-ones against neighboring values. Unsupported builds print `skipped`.

## Dependencies
The file includes `int_lib.h` and `<stdio.h>`. It depends on `%librt`, `librt_has_ucmpti2`, and compiler support for 128-bit integer types.

## Integration Points
This is the 128-bit counterpart to `ucmpdi2_test.c` and uses compiler-rt's word-union helpers for diagnostics. The source-level `CRT_HAS_128BIT` guard and lit `int128` requirement align the test with target capability discovery.

## Risks
Coverage is table-driven and not exhaustive across all 128-bit ranges. Because unsupported configurations return success after printing `skipped`, test infrastructure must ensure real execution occurs where 128-bit support is expected.

## Test/Build Signals
Enabled runs return `0` after all comparisons match. Failures print operands as full 128-bit hexadecimal high/low pairs plus the actual and expected return code. Non-128-bit builds print `skipped`.
