# Research: sources/linux/arch/x86/math-emu/wm_shrx.S

## Purpose
Provides 64-bit right-shift helpers with and without sticky-bit style loss tracking, primarily for integer rounding and reduced-precision argument preparation.

## Important APIs/Data Structures
- Exports `FPU_shrx(void *arg1, unsigned arg2)` and `FPU_shrxs(void *arg1, unsigned arg2)`.
- Treats the input as a 64-bit quantity and uses `%eax` as an extra extension/result register.

## Control Flow
- `FPU_shrx()` shifts a conceptual 96-bit `[arg][eax=0]` quantity right and returns the shifted-out extension in `%eax`.
- `FPU_shrxs()` does the same but compresses lost-bit information into `%eax` so callers can distinguish “exactly half” from “more than half” and other inexact cases.
- Both split work into `<32`, `32..63`, `64..95`, and `>=96` ranges for efficient shifting.

## Dependencies
- Includes `fpu_emu.h` for layout and calling-convention macros.

## Integration Points
- `FPU_shrx()` is used by `poly_tan.c` for small-argument alignment.
- `FPU_shrxs()` is used by `FPU_round_to_int()` in `reg_ld_str.c`, so its sticky-bit encoding is part of integer-conversion correctness.

## Risks
- The sticky-bit contract in `FPU_shrxs()` is subtle and easy to break if altered without updating rounding callers.
- Assembly is 32-bit-specific and assumes the caller understands the `%eax` return convention in detail.

## Test/Build Signals
- No direct tests.
- Indirectly exercised by integer store conversions and any path that relies on half-vs-more-than-half rounding decisions.
