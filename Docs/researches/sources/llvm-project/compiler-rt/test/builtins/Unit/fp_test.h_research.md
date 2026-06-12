# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/fp_test.h

## Purpose
`fp_test.h` is a shared testing utility header for compiler-rt builtins unit tests that need exact floating-point bit-pattern construction, comparison, and special-value generation. It lets tests express expected results as integer encodings and compare returned floating values without depending on unsafe casts or target-specific aliasing.

## Important APIs/Data Structures
- Representation helpers: `fromRep16`, `fromRep32`, `fromRep64`, `fromRep128`, `toRep16`, `toRep32`, `toRep64`, and `toRep128` convert between integer encodings and floating values using `memcpy`.
- Result comparators: `compareResultH`, `compareResultF`, `compareResultD`, `compareResultF128`, `compareResultF80`, and `compareResultCMP` return zero on success and tolerate non-canonical NaN payloads where appropriate.
- Special-value builders: `makeQNaN*`, `makeNaN*`, `makeInf*`, and `makeNegativeInf*` construct NaNs and infinities for half, single, double, 80-bit extended, and 128-bit formats when the target macros enable them.
- `enum EXPECTED_RESULT` plus `expectedStr` encode relational expectations for comparison builtins.

## Control Flow
The header is all inline helper code. Tests include it, construct inputs from exact bit representations, call a builtin under test, and pass the result through a comparator or special-value constructor. Conditional blocks expose 80-bit and 128-bit helpers only when `HAS_80_BIT_LONG_DOUBLE` or `CRT_HAS_TF_MODE` says the target supports the format.

## Dependencies
Includes are `<assert.h>`, `<limits.h>`, `<stdint.h>`, `<stdlib.h>`, `<string.h>`, `"int_types.h"`. The header depends on `int_types.h` for compiler-rt integer and floating typedefs such as `tf_float`, `xf_float`, and union-style representation types used by the 80-bit helpers.

## Integration Points
This header is included by the listed floating-point multiply, quad comparison, and conversion tests. It is the central contract for exact result checking, so changes to NaN acceptance or representation conversion directly affect many compiler-rt builtin tests.

## Risks
Bit layout assumptions are deliberately target-specific and guarded, but an incorrect target macro can expose helpers for an unsupported format. NaN comparison is intentionally permissive for canonical expected NaNs, which is useful for portable tests but can hide payload/sign differences unless a test opts into exact representation checks.

## Test/Build Signals
- This file has no standalone `RUN` line; it is validated through tests that include it.
- Conditional support is controlled by `COMPILER_RT_HAS_FLOAT16`, `CRT_HAS_TF_MODE`, and `HAS_80_BIT_LONG_DOUBLE`.
