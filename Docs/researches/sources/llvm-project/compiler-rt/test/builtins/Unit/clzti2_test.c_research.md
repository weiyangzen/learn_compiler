# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/clzti2_test.c

## Purpose
This test validates `__clzti2`, compiler-rt's 128-bit leading-zero-count helper, when 128-bit integer support is available.

## Important APIs/Data Structures
Inside `CRT_HAS_128BIT`, it declares `COMPILER_RT_ABI int __clzti2(ti_int a)`. The test uses `make_ti()` and `twords` from `int_lib.h` to build and print 128-bit values.

## Control Flow
`main()` computes `N` from `sizeof(ti_int) * CHAR_BIT` and tests nonzero values with leading one bits in the low half, near the high-half boundary, and at the top bit. Without 128-bit support it prints `skipped`.

## Dependencies
The file depends on `int_lib.h`, `<stdio.h>`, `CRT_HAS_128BIT`, and lit requirements `librt_has_clzti2` and `int128`.

## Integration Points
The direct ABI declaration checks the compiler-rt helper linked through `%librt`. It complements the 32-bit and 64-bit CLZ helper tests.

## Risks
Zero input is undefined and not tested. Correctness depends on `make_ti()` constructing the expected high/low representation consistently across targets.

## Test/Build Signals
On supported targets, mismatches print the full 128-bit input and counts. Unsupported 128-bit configurations print `skipped` and return success.
