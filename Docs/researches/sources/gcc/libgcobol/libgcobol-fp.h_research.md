# Research: sources/gcc/libgcobol/libgcobol-fp.h

## Purpose

`libgcobol-fp.h` is the floating-point portability layer for libgcobol’s 128-bit numeric operations. It abstracts the concrete FP128 type and the related function/literal/string-conversion spellings so the rest of the runtime can write against a single macro interface.

In practice, this header determines how files like `intrinsic.cc` access 128-bit transcendental math and string conversion across platforms with different compiler/runtime support.

## Important APIs and Data Structures

The header is macro-based rather than type- or function-based.

### Selected FP128 type abstraction

Depending on compile-time feature macros, it defines:

- `GCOB_FP128` as `long double`
- or `GCOB_FP128` as `_Float128`
- or `GCOB_FP128` as `__float128`

### Associated helper macros

For the chosen representation, it also defines:

- `GCOB_FP128_LITERAL(lit)`
  - Appends the correct literal suffix (`l`, `f128`, or `q`).

- `FP128_FUNC(funcname)`
  - Selects the correct math entry point (`funcnamel`, `funcnamef128`, or `funcnameq`-style expansion).

- `FP128_FMT`
  - Format modifier used by callers building format strings.

- `strtofp128(nptr, endptr)`
  - Normalized string-to-FP128 conversion macro.

- `strfromfp128(str, n, format, fp)`
  - Normalized FP128-to-string formatting macro.

### Optional libquadmath inclusion

- If `USE_QUADMATH` is set, the header includes `"quadmath.h"`.
- The comment indicates the assumption that libquadmath is needed when the platform does not expose the required FP128 string conversions and representative math functions directly.

## Control Flow

The header is a compile-time dispatch table:

1. Check whether `long double` already has IEEE-like 113-bit mantissa and the expected exponent range.
2. Otherwise check for `_Float128` with IEC 60559 support.
3. Otherwise check for `__float128`.
4. Otherwise emit `#error "libgcobol requires 128b floating point"`.

There is no runtime branching; all selection is resolved by the preprocessor.

## Dependencies

- Requires `config.h` to be included first, as stated in the comment.
- Relies on compiler predefined macros such as `__LDBL_MANT_DIG__`, `__LDBL_MIN_EXP__`, `__FLT128_MANT_DIG__`, `__FLT128_MIN_EXP__`, and `USE_IEC_60559`.
- May depend on `quadmath.h` and libquadmath at build/link time when `USE_QUADMATH` is enabled.

## Integration Points

- Included directly by numeric runtime implementation files such as `intrinsic.cc`.
- Drives which math symbols those files call through `FP128_FUNC(...)`.
- Governs parsing/formatting behavior for any runtime code converting FP128 values to or from strings.
- Affects ABI and precision characteristics indirectly, because downstream code stores values in `GCOB_FP128`.

## Risks

- Build portability depends on at least one supported 128-bit floating-point path being available; otherwise the runtime cannot compile.
- Different selected implementations (`long double`, `_Float128`, `__float128`) may have subtle differences in library support, formatting behavior, and linkage requirements.
- Because the layer is macro-driven, misuse is easy: callers must consistently use the abstraction macros rather than hardcoding suffixes or function names.
- The `USE_QUADMATH` path introduces an extra external dependency and potential toolchain/linker variance.

## Test/Build Signals

- The explicit `#error` is the strongest build signal: unsupported FP128 environments fail immediately at compile time.
- The header documents a required include order (`config.h` first), which is a build contract for all consumers.
- Successful compilation of downstream math-heavy files is a practical signal that the chosen FP128 branch exposes the required function and formatting symbols.
