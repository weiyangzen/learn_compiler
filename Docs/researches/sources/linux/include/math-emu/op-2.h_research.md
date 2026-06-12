# Research: sources/linux/include/math-emu/op-2.h

## Purpose

This header implements the two-word fraction backend for the soft-fp math emulator. It provides storage, shifts, comparisons, raw pack/unpack, arithmetic, multiply/divide/square-root algorithms, integer assembly, and conversion helpers for significands represented as low/high words.

## Important APIs/Data Structures

- Fraction layout: `_FP_FRAC_DECL_2` declares `X##_f0` and `X##_f1`; high/low/word accessors map to those fields.
- Shift operations: `_FP_FRAC_SLL_2`, `_FP_FRAC_SRL_2`, and `_FP_FRAC_SRS_2` handle cross-word carries and sticky right shifts.
- Arithmetic wrappers: `_FP_FRAC_ADDI_2`, `_FP_FRAC_ADD_2`, `_FP_FRAC_SUB_2`, `_FP_FRAC_DEC_2`, `_FP_FRAC_CLZ_2`, and their lower-level `__FP_*` forms.
- Predicates/constants: negative, zero, overflow, equality, greater-than, greater-or-equal checks, plus `_FP_ZEROFRAC_2`, `_FP_MINFRAC_2`, and `_FP_MAXFRAC_2`.
- Raw pack/unpack: `_FP_UNPACK_RAW_2`, `_FP_UNPACK_RAW_2_P`, `_FP_PACK_RAW_2`, and `_FP_PACK_RAW_2_P`.
- Multiplication algorithms: `_FP_MUL_MEAT_2_wide`, `_FP_MUL_MEAT_2_wide_3mul`, `_FP_MUL_MEAT_2_gmp`, and `_FP_MUL_MEAT_2_120_240_double`.
- Division and square root: `_FP_DIV_MEAT_2_udiv`, `_FP_DIV_MEAT_2_gmp`, and `_FP_SQRT_MEAT_2`.
- Assembly/conversion: `_FP_FRAC_ASSEMBLE_2`, `_FP_FRAC_DISASSEMBLE_2`, `_FP_FRAC_CONV_1_2`, and `_FP_FRAC_CONV_2_1`.

## Control Flow

Two-word shifts branch on whether the shift count is smaller than one word. Small shifts move bits between `f0` and `f1`; large shifts move the high word into the low slot or clear the fraction. Sticky right shift records any discarded low bits in the final low bit for later rounding.

Addition and subtraction are routed through `add_ssaaaa` and `sub_ddmmss` in the active branch, replacing the fallback C carry/borrow implementations inside the disabled `#if 0` block. Raw unpack and pack copy `frac0`, `frac1`, exponent, and sign between format-specific unions and soft-fp variables.

Multiplication forms a four-word intermediate and then sticky-right-shifts it back to the working fraction width. The 3-multiply variant trades extra add/subtract work for one fewer multiplication. The double-assisted variant is specialized for 64-bit words and 106-to-120 working fraction bits. Division normalizes the denominator, estimates quotient words with `udiv_qrnnd`, corrects overestimates, and sets sticky state for nonzero remainders. Square root builds high and low result words in phases, shifting the remainder after each trial bit.

## Dependencies

The header depends on `_FP_W_TYPE`, `_FP_WS_TYPE`, `_FP_W_TYPE_SIZE`, `_FP_WORK_ROUND`, `_FP_WORK_STICKY`, `_FP_WFRACBITS_*`, `_FP_WFRACXBITS_*`, `_FP_OVERFLOW_*`, `__FP_CLZ`, `add_ssaaaa`, `sub_ddmmss`, `udiv_qrnnd`, `umul_ppmm`, optional GMP-style `mpn_mul_n`/`mpn_divrem`, and four-word helpers from `op-4.h`. Raw operations depend on `union _FP_UNION_<fs>` definitions.

## Integration Points

`double.h` routes double precision to this backend when `_FP_W_TYPE_SIZE < 64`. The backend also cooperates with `op-1.h` and `op-4.h` for widening, narrowing, and intermediate products. Architecture-specific soft-fp configuration determines which multiply/divide meat macro is selected for a format.

## Risks

- Carry/borrow correctness depends on target low-level macros matching the expected operand order.
- Several algorithms mutate input operands such as `Y` during normalization; callers must only use them through the expected soft-fp templates.
- The double-assisted multiplication path has a narrow valid range and calls `abort()` if used outside it.
- Sticky-bit and quotient-correction details affect IEEE rounding; small changes can create rare precision failures.
- GMP-style variants require external multi-precision routines not declared here.

## Test/Build Signals

Build coverage should include a 32-bit-word soft-fp configuration where double precision uses two words. Tests should cover cross-word shifts, add/subtract carry and borrow, raw double pack/unpack through the two-word layout, multiplication with high carries, division quotient correction, square-root sticky/round bits, and conversions between one-word and two-word representations.
