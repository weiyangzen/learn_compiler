# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/truncxfhf2_test.c

## Purpose
This file tests conversion from 80-bit extended precision to half precision through the `__truncxfhf2` builtin. It is enabled only when the platform has an 80-bit `long double` representation.

## Important APIs/Data Structures
The external API is `TYPE_FP16 __truncxfhf2(xf_float f)`. The helper `test_truncxfhf2(uint16_t inputHi, uint64_t inputLo, uint16_t e)` builds an `xf_float` using `F80FromRep80`, calls the builtin, and compares the half result with `compareResultH`. Expected values are exact 16-bit half encodings.

## Control Flow
When `HAS_80_BIT_LONG_DOUBLE` is true, `main` tests a small positive value, a small negative value, zero, smallest positive and negative nonzero values in the selected mapping, positive and negative infinity, and NaN. If the platform lacks 80-bit long double support, `main` prints `skipped`.

## Dependencies
The file includes `<stdio.h>` and `fp_test.h`. It requires `TYPE_FP16`, `xf_float`, `F80FromRep80`, `compareResultH`, and `toRep16` from the fp-test infrastructure. Lit requires `librt_has_truncxfhf2`.

## Integration Points
This test covers the x87-to-half path and complements `trunctfxf2_test.c`, which converts in the opposite direction family from binary128 to x87. It uses source-level feature detection instead of assuming all targets expose F80.

## Risks
Coverage is concise and does not exhaustively test half rounding boundaries or overflow thresholds. Since inputs are raw F80 encodings, the test depends on `fp_test.h` constructing values with the ABI layout expected by the builtin.

## Test/Build Signals
Enabled runs exit `0` after all exact half comparisons pass. Failures print the source F80 value and actual/expected half encodings. Unsupported targets print `skipped`.
