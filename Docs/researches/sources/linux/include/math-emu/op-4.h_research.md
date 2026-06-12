# Research: sources/linux/include/math-emu/op-4.h

## Purpose

This header implements the four-word fraction backend for the soft-fp math emulator. It supports large significands by representing fractions as `X##_f[4]` and provides multi-word shifts, comparisons, raw pack/unpack, multiply/divide/square-root algorithms, carry/borrow helpers, integer assembly, and conversions to and from smaller fraction widths.

## Important APIs/Data Structures

- Fraction layout: `_FP_FRAC_DECL_4`, `_FP_FRAC_COPY_4`, `_FP_FRAC_SET_4`, `_FP_FRAC_HIGH_4`, `_FP_FRAC_LOW_4`, and `_FP_FRAC_WORD_4`.
- Shift operations: `_FP_FRAC_SLL_4`, `_FP_FRAC_SRL_4`, and `_FP_FRAC_SRS_4` operate across four words and maintain sticky state for right shifts.
- Arithmetic/predicates: `_FP_FRAC_ADD_4`, `_FP_FRAC_SUB_4`, `_FP_FRAC_DEC_4`, `_FP_FRAC_ADDI_4`, zero/min/max constants, zero/negative/overflow/equality/greater-than/greater-or-equal checks, and `_FP_FRAC_CLZ_4`.
- Raw format conversion: `_FP_UNPACK_RAW_4`, `_FP_UNPACK_RAW_4_P`, `_FP_PACK_RAW_4`, and `_FP_PACK_RAW_4_P`.
- Multiplication: `_FP_MUL_MEAT_4_wide` builds an eight-word product using pairwise one-word multiplies; `_FP_MUL_MEAT_4_gmp` delegates to `mpn_mul_n`.
- Division/sqrt: helper `umul_ppppmnnn`, `_FP_DIV_MEAT_4_udiv`, and `_FP_SQRT_MEAT_4`.
- Internal helpers: `__FP_FRAC_SET_4`, `__FP_FRAC_ADD_3`, `__FP_FRAC_ADD_4`, `__FP_FRAC_SUB_3`, `__FP_FRAC_SUB_4`, `__FP_FRAC_DEC_3`, `__FP_FRAC_DEC_4`, and `__FP_FRAC_ADDI_4`.
- Conversions/assembly: `_FP_FRAC_CONV_1_4`, `_FP_FRAC_CONV_2_4`, `_FP_FRAC_CONV_4_1`, `_FP_FRAC_CONV_4_2`, `_FP_FRAC_ASSEMBLE_4`, and `_FP_FRAC_DISASSEMBLE_4`.

## Control Flow

Four-word left and right shifts compute a whole-word skip and intra-word shift, then move array elements in the needed direction and clear vacated slots. Sticky right shift first ORs together discarded words and bit fragments, performs the shift, clears high words, and finally ORs the low bit if any discarded bit was nonzero.

Raw unpack/pack copy four fraction fields plus exponent and sign between soft-fp arrays and format-specific unions. Multiplication expands to an eight-word intermediate `_z`, accumulates all pairwise products with explicit carry propagation, then normalizes by sticky-right-shifting the product and copying the low four result words. Division normalizes the denominator, generates quotient words from high to low with `udiv_qrnnd`, corrects overestimates by adding back the divisor, and sets sticky on a nonzero final remainder. Square root iterates through result words from high to low, testing trial sums and subtracting accepted values from the remainder.

## Dependencies

The header depends on `_FP_W_TYPE`, `_FP_WS_TYPE`, `_FP_I_TYPE`, `_FP_W_TYPE_SIZE`, `_FP_WORK_ROUND`, `_FP_OVERFLOW_*`, `UWtype`, `udiv_qrnnd`, `umul_ppmm`, optional `mpn_mul_n`, and eight-word helpers from `op-8.h`. Raw pack/unpack depends on `union _FP_UNION_<fs>` having `frac0` through `frac3`, `exp`, and `sign` fields.

## Integration Points

This backend serves formats requiring four machine words of working fraction and also supplies the intermediate arithmetic used by the two-word backend. It integrates with `op-8.h` for eight-word products in multiplication and with the generic soft-fp templates that choose a backend based on format and word size.

## Risks

- Multi-word shift loops assume valid shift counts and signed loop indices that can walk down to zero.
- `_FP_FRAC_CLZ_4` appears to call `__FP_CLZ(R, X##_f[2])` in the branch where `X##_f[1]` is nonzero, which is a suspicious source-level signal for incorrect leading-zero counts in that path.
- The comments acknowledge some conversions are "somewhat bogus" because they rely on internal layouts of smaller backends.
- Division and multiplication heavily depend on exact carry/borrow propagation; small macro changes can break rare high-word cases.
- GMP-backed multiplication requires external routines and matching array layout.

## Test/Build Signals

Build coverage should compile a soft-fp format that uses the four-word backend and a configuration where `op-8.h` is available. Behavioral tests should stress shifts by 0, intra-word, word-sized, and multi-word counts; compare and leading-zero behavior; raw pack/unpack round trips; high-carry multiplication; division correction paths; square-root rounding; and conversions between one-, two-, and four-word fractions.
