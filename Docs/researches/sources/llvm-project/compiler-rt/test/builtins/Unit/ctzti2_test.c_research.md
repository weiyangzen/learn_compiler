# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/ctzti2_test.c

## Purpose
This test validates `__ctzti2`, compiler-rt's 128-bit trailing-zero-count helper, on targets with 128-bit integer support.

## Important APIs/Data Structures
Under `CRT_HAS_128BIT`, it declares `COMPILER_RT_ABI int __ctzti2(ti_int a)`. `make_ti()` constructs high/low-half test values, and `twords` formats 128-bit diagnostics.

## Control Flow
Supported runs test low-half values, high-half-only values with zero low halves, and top-bit cases with expected counts up to 127. Unsupported configurations print `skipped`.

## Dependencies
Dependencies are `int_lib.h`, `<stdio.h>`, `CRT_HAS_128BIT`, and lit requirements `librt_has_ctzti2` and `int128`.

## Integration Points
The file links `%librt` and directly validates the compiler-rt 128-bit CTZ ABI helper.

## Risks
Zero input is undefined and not covered. The high-half cases rely on `make_ti()` preserving exact high/low construction across the target representation.

## Test/Build Signals
Supported success exits `0`. Failures print the full 128-bit input and mismatched counts; unsupported builds print `skipped`.
