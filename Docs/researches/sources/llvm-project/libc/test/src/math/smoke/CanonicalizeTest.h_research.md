# Research: sources/llvm-project/libc/test/src/math/smoke/CanonicalizeTest.h

## Purpose
This header defines reusable tests for `canonicalize` math functions, including normal floating-point values and x86 80-bit pseudo/unnormal encodings.

## Important APIs/Data Structures
- `CanonicalizeTest<T>` derives from `FEnvSafeTest`.
- `CanonicalizeFunc` is `int (*)(T *, const T *)`.
- `TEST_SPECIAL` and `TEST_REGULAR` clear and check fenv exceptions around function calls.
- `FPBits<T>` and `_u96`/`_u128` integer literals build raw x86 extended-precision encodings.
- `LIST_CANONICALIZE_TESTS` and `X86_80_SPECIAL_CANONICALIZE_TEST` generate concrete tests.

## Control Flow
`testSpecialNumbers` checks zero, signed zero, infinities, and signaling NaN conversion to quiet NaN with `FE_INVALID`. `testX64_80SpecialNumbers` is enabled only for `X86_Binary80` and covers pseudo infinities, pseudo NaNs, pseudo denormals, and unnormal values. `testRegularNumbers` copies representative positive and negative finite values without exceptions.

## Dependencies
The header undefines system fenv use, then depends on `FEnvImpl`, `FPBits`, integer literal helpers, `FEnvSafeTest`, `FPMatcher`, `Test`, and `hdr/math_macros.h`.

## Integration Points
Concrete canonicalize tests include this header for `canonicalize`, `canonicalizef`, `canonicalizel`, and f16/f128/bf16 variants. The x86-specific macro protects platform-dependent long-double behavior.

## Risks
Raw 80-bit encodings depend on `__SIZEOF_LONG_DOUBLE__` layout and can be fragile across ABI changes. The generated test name `RegularNubmers` contains a spelling typo but is part of the test surface. The macros use a variable named `f`, so helper calls must pass a function pointer in the expected scope.

## Test/Build Signals
Passing tests indicate canonicalization preserves regular values, reports invalid encodings correctly, raises `FE_INVALID` for signaling cases, and handles x86 extended pseudo encodings where applicable.
