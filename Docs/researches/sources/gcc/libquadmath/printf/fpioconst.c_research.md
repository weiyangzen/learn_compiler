# Research: sources/gcc/libquadmath/printf/fpioconst.c

## Purpose
This file materializes the large precomputed mpn constants used in floating-point to decimal and decimal to floating-point conversion. It stores powers of ten as limb arrays and exposes metadata describing their offsets, sizes, and binary exponent ranges.

## Important APIs/Data Structures
- `const mp_limb_t __tens[]`: flat storage for the limbs of `10^(2^i)` constants.
- `const struct mp_power _fpioconst_pow10[FPIOCONST_POW10_ARRAY_SIZE]`: metadata table mapping each power to its offset, array size, positive exponent bound, and negative exponent bound.
- Per-constant macros such as `TENS_P0_IDX`, `TENS_P0_SIZE`, etc., generated differently for 32-bit and 64-bit limb builds.
- Conditional inclusion of larger tables when `FLT128_MAX_EXP > 1024`.

## Control Flow
There is effectively no runtime control flow besides static initialization. The file has compile-time branching on limb size and floating-point range, then defines:
1. the packed `__tens` limb table;
2. the `_fpioconst_pow10` descriptor array pointing into that packed storage.

## Dependencies
- `<config.h>`
- `gmp-impl.h`
- `fpioconst.h`
- compile-time constants such as `BITS_PER_MP_LIMB` and `FLT128_MAX_EXP`

## Integration Points
- The constants are consumed by mpn-based conversion code for `printf` and string-to-float routines.
- `fpioconst.h` defines the external ABI and structural metadata for this file.
- Because the data is packed into one flat array, callers use `arrayoff` and `arraysize` from `_fpioconst_pow10` rather than individual named symbols.

## Risks
- The file is almost entirely generated data; manual edits are risky and hard to review.
- The descriptor table must stay synchronized with the packed offsets and sizes.
- Divergence between 32-bit and 64-bit limb tables would be hard to detect without dedicated conversion tests.

## Test/Build Signals
- Build signal: compile-time errors will catch unsupported limb sizes, but not bad constant content.
- Functional signal: decimal formatting and parsing of extreme exponents provide the best end-to-end coverage.
- Regression signal: tests near exponent boundaries should confirm the `p_expo` and `m_expo` metadata remains consistent with actual stored powers.
