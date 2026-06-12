# Research: sources/llvm-project/compiler-rt/test/builtins/Unit/floatuntidf_test.c

## Purpose
This unit test validates `__floatuntidf`, the compiler-rt builtin that converts a `tu_int` unsigned 128-bit integer into `double`. The cases focus on exact conversion boundaries, exponent changes, and round-to-nearest-even behavior for unsigned 128-bit integer to IEEE double precision.

## Important APIs/Data Structures
- Tested builtin: `__floatuntidf`.
- Input type: `tu_int`, built directly from integer literals or `make_ti` for high/low 128-bit words.
- Expected type: `double`.
- Helper function(s): `__floatuntidf`, `main`, `test__floatuntidf`.
- Dependencies include `"int_lib.h"`, `<float.h>`, `<stdio.h>`.

## Control Flow
`main` runs a sequence of `test__floatuntidf` checks. Each helper calls `__floatuntidf`, compares the result with an expected floating value, prints a diagnostic containing the input and expected result on mismatch, and returns nonzero to fail the executable. The body is guarded by `CRT_HAS_128BIT`.

## Dependencies
The test depends on compiler-rt integer typedefs from `int_lib.h`; `floatuntidf` also uses floating format helpers where included. The lit substitution links the builtins runtime via `%librt`.

## Integration Points
The file is part of the builtins unit suite and exercises the runtime symbol exported by compiler-rt. It complements signed and narrower conversion tests by covering unsigned 128-bit source values and target-specific floating encodings.

## Risks
The main risk is format drift: expected literals assume a particular floating representation and rounding mode. Tests guarded out on unsupported targets print or return success without exercising the builtin, so feature coverage depends on lit and preprocessor configuration matching the runtime library.

## Test/Build Signals
- Lit command(s): `%clang_builtins %s %librt -o %t && %run %t`.
- Required feature(s): `librt_has_floatuntidf`, `int128`.
- Compile-time guards include `CRT_HAS_128BIT`, `CRT_HAS_128BIT`.
