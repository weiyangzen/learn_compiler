# Research: sources/llvm-project/libc/src/__support/FPUtil/x86_64/nearest_integer.h

## Purpose
Implements x86-64 SSE4.2 nearest-integer helpers for float and double using rounding instructions.

## Important APIs/Data Structures
The APIs are `fputil::nearest_integer(float)` and `fputil::nearest_integer(double)`. They use `__m128`, `__m128d`, `_mm_round_ss`, `_mm_round_sd`, and `_MM_ROUND_NEAREST | _MM_FROUND_NO_EXC`.

## Control Flow
Each function loads the scalar into an SSE register, rounds the scalar lane to nearest without raising exceptions, and returns lane zero.

## Dependencies
The header requires x86_64 and `__SSE4_2__`, includes common/config macros and `<immintrin.h>`.

## Integration Points
`FPUtil/nearest_integer.h` includes this file when x86_64 SSE4.2 support is configured.

## Risks
The implementation uses vector subscript syntax (`ymm[0]`), which depends on compiler support for intrinsic vector types. It always uses nearest rounding and suppresses exceptions, so it intentionally ignores the dynamic rounding mode.

## Test/Build Signals
Builds must include SSE4.2 flags. Tests should include half-way cases, negative numbers, large exact integers, NaN/infinity behavior, and confirm no fenv exceptions are raised.
