# Research: sources/gcc/libgfortran/generated/pow_m16_m16.c

## Purpose
`pow_m16_m16` is the generated unsigned-power helper for a `UNSIGNED(16)` base and `UNSIGNED(16)` exponent. Unlike the signed integer helpers, this file is explicitly designed for modulo arithmetic, so wraparound is part of the contract rather than an overflow bug.

## Important APIs/Data Structures
- `pow_m16_m16(GFC_UINTEGER_16 x, GFC_UINTEGER_16 n)` is the exported scalar runtime entry point.
- `power_simple_m16_m16` is the local inline binary-exponentiation worker that performs the actual repeated-squaring loop on unsigned values.
- `GFC_UINTEGER_16` stores both the base and the running result, while `GFC_UINTEGER_16` stores the exponent width used for shifting and odd-bit tests.
- The `mask` constant is computed as `(GFC_UINTEGER_16)(-1) / 2`, giving the largest exponent residue needed for the odd-base Euler reduction.

## Control Flow
The wrapper handles the easy cases first: `n == 0` returns one and `x == 0` returns zero. For odd bases it applies the generated number-theory shortcut documented in the source comment, reducing the exponent with `mask` before calling `power_simple_m16_m16` because odd values repeat modulo `2^m`. For even bases it checks whether the exponent exceeds the bit width of the base type and returns zero immediately in that case; otherwise it evaluates the unreduced power with `power_simple_m16_m16`, which performs the same low-bit multiply and repeated squaring pattern used by the other power families.

## Dependencies
This file depends only on `libgfortran.h` for the exact-width unsigned typedefs and export support. Its arithmetic relies on well-defined unsigned wraparound, so it does not need external overflow helpers or libm functions.

## Integration Points
The helper supports the GNU Fortran unsigned `**` runtime path for this exact width pairing. It complements the signed `pow_i*` helpers but encodes different semantics, so callers that lower unsigned exponentiation can stay entirely inside libgfortran instead of synthesizing custom modulo-arithmetic loops.

## Risks
The optimization for odd bases depends on the modulus being a power of two and on the unsigned-width interpretation matching the generated source comments; if those assumptions ever change, this shortcut becomes wrong even though the fallback repeated-squaring loop would still be valid. Even-base handling also collapses any exponent larger than the base bit width directly to zero, which is correct for powers of two factors but easy to misread if someone expects a checked overflow path. Because this family is newer generated code, broad regression coverage matters more here than in the older signed-power helpers.

## Test/Build Signals
Compilation is gated by `HAVE_GFC_UINTEGER_16` and `HAVE_GFC_UINTEGER_16`. The file header dates (`2025-2026`) and the dedicated modulo-arithmetic comment are useful provenance signals, while runtime tests should cover odd/even bases, exponent zero, and exponents on both sides of the `sizeof(x) * 8` cutoff.
