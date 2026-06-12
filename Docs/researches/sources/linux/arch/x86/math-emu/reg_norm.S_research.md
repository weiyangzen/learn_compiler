# Research: sources/linux/arch/x86/math-emu/reg_norm.S

## Purpose
Provides assembly helpers to normalize an `FPU_REG` significand and adjust its exponent, with one variant that reports overflow/underflow and one that suppresses them.

## Important APIs/Data Structures
- Exports `FPU_normalize(FPU_REG *n)` and `FPU_normalize_nuo(FPU_REG *n)`.
- Operates directly on `FPU_REG` fields `SIGH`, `SIGL`, and `EXP`.

## Control Flow
- Checks whether the significand is already normalized via the top bit of `SIGH`.
- If not, shifts left by either 1–31 bits or 32+ bits depending on where the leading one is, decrementing the exponent accordingly.
- `FPU_normalize()` then classifies the adjusted exponent as valid, zero, underflow, or overflow, calling `arith_underflow()`/`arith_overflow()` for the exceptional cases and rebiasing the exponent before return.
- `FPU_normalize_nuo()` performs the same shift logic but skips underflow/overflow signaling and only returns `TAG_Valid` or `TAG_Zero`.

## Dependencies
- Includes `fpu_emu.h` for field offsets and tag/exponent constants.
- Calls `arith_underflow` and `arith_overflow` in the signaling variant.

## Integration Points
- Used by load/conversion paths, denormal repair, and arithmetic helpers that need a normalized `FPU_REG` before rounding or further operations.
- The no-underflow/overflow variant is especially important for intermediate conversions where architectural exceptions should not yet fire.

## Risks
- Assembly layout is tightly bound to `FPU_REG` field offsets and 32-bit x86 calling conventions.
- `FPU_normalize_nuo()` intentionally leaves exceptional-range exponents untouched, so callers must know whether they still need architectural range checks.

## Test/Build Signals
- No standalone tests.
- Behavior is exercised transitively by almost every arithmetic and conversion path in `math-emu`.
