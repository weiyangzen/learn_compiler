# Research: sources/linux/arch/riscv/lib/strnlen.S

## Purpose
Implements length calculation with an upper bound, including a ZBB fast path derived from `strlen`.

## Important APIs/data structures
- `strnlen` with alias `__pi_strnlen`.
- `strnlen_zbb`.

## Control flow
- Scalar path increments until either NUL or the maximum length is reached.
- ZBB path handles zero max length, aligns the pointer, scans by words, and clamps the computed result with `minu(..., maxlen)` so the answer never exceeds the bound.

## Dependencies
- Alternative patching and ZBB support.

## Integration points
- Exported bounded string length primitive.

## Risks
- Like `strlen`, fast-path correctness depends on endian-specific bit-search logic.
- Bound clamping is part of correctness, not only safety.

## Test/build signals
- ZBB-dependent fast-path inclusion.
- Runtime signal is correct answers for empty strings, bounded truncation, and misaligned inputs.
