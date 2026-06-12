# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/floatuntisf_test.c

## Purpose
This unit test validates `__floatuntisf`, the compiler-rt builtin that converts a `tu_int` unsigned 128-bit integer into `float`. The cases focus on exact conversion boundaries, exponent changes, and round-to-nearest-even behavior for unsigned 128-bit integer to IEEE single precision.

## Important APIs/Data Structures
- Tested builtin: `__floatuntisf`.
- Input type: `tu_int`, built directly from integer literals or `make_ti` for high/low 128-bit words.
- Expected type: `float`.
- Helper function(s): `__floatuntisf`, `main`, `test__floatuntisf`.
- Dependencies include `"int_lib.h"`, `<float.h>`, `<stdio.h>`.

## Control Flow
`main` runs a sequence of `test__floatuntisf` checks. Each helper calls `__floatuntisf`, compares the result with an expected floating value, prints a diagnostic containing the input and expected result on mismatch, and returns nonzero to fail the executable. The body is guarded by `CRT_HAS_128BIT` and `HAS_80_BIT_LONG_DOUBLE`, reflecting dependencies on 128-bit integers and the local long-double mode.

## Dependencies
The test depends on compiler-rt integer typedefs from `int_lib.h`; `floatuntisf` also uses floating format helpers where included. The lit substitution links the builtins runtime via `%librt`.

## Integration Points
The file is part of the builtins unit suite and exercises the runtime symbol exported by compiler-rt. It complements signed and narrower conversion tests by covering unsigned 128-bit source values and target-specific floating encodings.

## Risks
The main risk is format drift: expected literals assume a particular floating representation and rounding mode. Tests guarded out on unsupported targets print or return success without exercising the builtin, so feature coverage depends on lit and preprocessor configuration matching the runtime library.

## Test/Build Signals
- Lit command(s): `%clang_builtins %s %librt -o %t && %run %t`.
- Required feature(s): `librt_has_floatuntisf`.
- Compile-time guards include `defined(CRT_HAS_128BIT) && HAS_80_BIT_LONG_DOUBLE`, `defined(CRT_HAS_128BIT) && HAS_80_BIT_LONG_DOUBLE`.
