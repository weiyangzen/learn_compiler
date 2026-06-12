# Research: sources/linux/arch/mips/math-emu/dp_simple.c

## Purpose
- Provides double-precision negation and absolute-value helpers, including compatibility behavior for pre-2008 IEEE modes.

## Important APIs/Data Structures
- `ieee754dp_neg()` and `ieee754dp_abs()` either flip sign bits directly when `ieee754_csr.abs2008` is enabled or fall back to arithmetic via `ieee754dp_sub()`/`ieee754dp_add()` under a forced rounding mode.
- Both helpers operate on `union ieee754dp` and preserve the shared IEEE754 CSR semantics.

## Control Flow
- The functions select between direct bit manipulation and arithmetic fallback depending on the CSR mode, then restore any temporary rounding-mode changes.

## Dependencies
- Depends on the common IEEE754 CSR state and on `dp_add.c`/`dp_sub.c` for the legacy arithmetic path.

## Integration Points
- Used by `cp1emu.c` for `abs.d` and `neg.d` instructions.

## Risks
- The dual-path behavior means mode-dependent regressions are possible even if one implementation path looks correct.

## Test/Build Signals
- Tests should cover both `abs2008` states, NaNs, negative zero, and ordinary finite operands.
