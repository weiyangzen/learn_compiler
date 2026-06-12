# Research: sources/linux/arch/arm/nwfpe/softfloat.h

## Purpose
This header defines the public software floating-point interface used by the ARM NWFPE implementation. It establishes the core floating-point types, rounding and exception constants, conditional extended-precision support, and the function prototypes implemented in `softfloat.c`.

## Important APIs/data structures
- Type aliases:
  - `float32` as `u32`
  - `float64` as `u64`
  - `floatx80` as a packed struct containing a 16-bit high word and 64-bit low significand
- Mode and status definitions:
  - `float_detect_tininess`
  - rounding mode enum with nearest-even, toward-zero, down, and up
  - exception flag enum with invalid, divide-by-zero, overflow, underflow, and inexact bits
- Public APIs are grouped by format:
  - integer conversions: `int32_to_float32`, `int32_to_float64`, optionally `int32_to_floatx80`
  - single-precision conversions and operations: `float32_to_int32`, `float32_add`, `float32_sqrt`, comparisons, signaling-NaN queries
  - double-precision equivalents
  - extended-precision equivalents under `#ifdef FLOATX80`
- Inline helpers provide low-overhead comparisons without NaN checks: `float32_eq_nocheck`, `float32_lt_nocheck`, `float64_eq_nocheck`, `float64_lt_nocheck`.

## Control flow
- This file does not implement algorithms; its control contribution is interface shaping.
- `CONFIG_FPE_NWFPE_XP` controls whether `FLOATX80` is defined, which in turn controls whether extended-precision types and prototypes are visible.
- Callers are expected to pass `struct roundingData *` into most arithmetic and conversion APIs so the implementation can read rounding policy and return exception flags out-of-band.
- The inline helpers encode fast-path control decisions for callers that already excluded NaNs.

## Dependencies
- Relies on integer typedefs like `u16`, `u32`, `u64`, `bits32`, `bits64`, and `flag` being available before inclusion.
- References `struct roundingData` without defining it, so callers also need the NWFPE state definition from the surrounding emulator headers.
- Shares compile-time behavior with `softfloat.c` through `FLOATX80` and the rounding/exception enums.

## Integration points
- `softfloat.c` is the direct implementation target for the prototypes in this header.
- The header provides the stable interface boundary between emulator/frontend code that prepares `roundingData` and the arithmetic backend that computes results.
- Extended precision integration is explicit: the same call sites can compile with or without `floatx80` support depending on configuration.
- The no-check comparison helpers are small but important integration points for callers that want branch-friendly comparisons after their own NaN filtering.

## Risks
- The header assumes several foundational typedefs and `struct roundingData` already exist; include-order mistakes would fail compilation in non-obvious ways.
- `floatx80` layout is endian-sensitive and packed/aligned manually, so ABI mistakes here would corrupt extended-precision behavior.
- Exception flag ordering was intentionally changed to match FPA11 bit layout; any code assuming canonical SoftFloat bit positions would mis-handle status.
- The `nocheck` comparison helpers are unsafe if callers forget the precondition that NaNs have already been excluded.

## Test/build signals
- Build configuration should verify both modes:
  - baseline without `CONFIG_FPE_NWFPE_XP`
  - extended-precision build with `CONFIG_FPE_NWFPE_XP`
- Header-level validation should focus on:
  - type size and layout assumptions for `floatx80`
  - visibility of `floatx80` APIs only in the XP-enabled build
  - correct propagation of rounding and exception constants into callers
- Successful compilation of `softfloat.c` against this header is the immediate build signal that the interface contract is coherent.
