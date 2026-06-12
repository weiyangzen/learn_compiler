# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/cmpti2_test.c

## Purpose
This test validates `__cmpti2`, compiler-rt's signed 128-bit comparison helper.

## Important APIs/Data Structures
Under `CRT_HAS_128BIT`, it declares `COMPILER_RT_ABI si_int __cmpti2(ti_int a, ti_int b)`. It uses `make_ti()` for high/low-half test cases and `twords` for formatted diagnostics. The return convention is `0` less, `1` equal, `2` greater.

## Control Flow
`main()` first tests scalar constants promoted to `ti_int`, then tests explicit high/low 128-bit pairs with different high halves and low halves. The wrapper compares the helper result and returns failure on the first mismatch. Unsupported configurations print `skipped`.

## Dependencies
Dependencies are `int_lib.h`, `<stdio.h>`, `CRT_HAS_128BIT`, and lit requirements `librt_has_cmpti2` and `int128`.

## Integration Points
This is an ABI-level compiler-rt helper test linked with `%librt`, complementing the 64-bit comparison test.

## Risks
The test emphasizes positive high/low ordering and equality. It does not exhaust signed negative 128-bit comparisons, so regressions limited to sign-bit ordering might need additional cases.

## Test/Build Signals
Supported targets exit `0` on success. Failures print both 128-bit operands as high/low hex plus actual and expected codes; unsupported targets print `skipped`.
