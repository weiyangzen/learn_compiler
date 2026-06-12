# Research: sources/linux/arch/sparc/lib/udivdi3.S

## Purpose
Implements `__udivdi3`, the software 64-bit unsigned division helper for SPARC32 environments where the compiler must call out for full-width division.

## Important APIs/Data Structures
- Public symbol: `__udivdi3`.
- Inlines repeated `udiv_qrnnd`-style long-division loops and an `umul_ppmm` multiply step.
- Uses `__clz_tab` to normalize divisors and choose shift counts for the general path.

## Control Flow
- The function first separates the easy case where the high divisor word is zero from the full multiword division path.
- Small-divisor cases use one or two inlined quotient/remainder loops directly on 32-bit pieces.
- General division normalizes the divisor, shifts numerator words into place, computes a tentative quotient, multiplies it back, and corrects overestimation when necessary.
- Final quotient words are moved into the return registers during `restore`.

## Dependencies
- Pure assembly helper with no local includes in the file body.
- Depends on `%y`, `udiv`, `mulscc`, `__clz_tab`, and SPARC ABI register layouts.

## Integration Points
- Acts as a compiler support routine for C code that performs 64-bit unsigned division on SPARC32.
- Closely related to the arithmetic helper macros mirrored in `sfp-util_32.h`.

## Risks
- Multi-path normalization logic is dense and historically derived from libgcc patterns; small edits can break only rare operand combinations.
- Divide-by-zero reaches hardware division behavior in one path, so semantics are subtle and architecture-bound.

## Test/Build Signals
- Standalone helper with several algorithmic branches rather than one uniform loop.
- Robust validation should cover high-word-zero divisors, normalized multiword divisors, and quotient-correction edge cases.
