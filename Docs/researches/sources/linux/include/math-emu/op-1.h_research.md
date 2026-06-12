# Research: sources/linux/include/math-emu/op-1.h

## Purpose

This header implements the one-word fraction backend for the soft-fp math emulator. It declares and manipulates significands that fit in a single `_FP_W_TYPE`, and supplies raw pack/unpack, arithmetic helpers, multiply/divide/square-root algorithms, integer assembly, and conversion macros for one-word formats.

## Important APIs/Data Structures

- Fraction storage macros: `_FP_FRAC_DECL_1`, `_FP_FRAC_COPY_1`, `_FP_FRAC_SET_1`, `_FP_FRAC_HIGH_1`, `_FP_FRAC_LOW_1`, and `_FP_FRAC_WORD_1`.
- Shift/update macros: `_FP_FRAC_ADDI_1`, `_FP_FRAC_SLL_1`, `_FP_FRAC_SRL_1`, `_FP_FRAC_SRS_1`, and the underlying `__FP_FRAC_SRS_1`.
- Arithmetic and predicates: `_FP_FRAC_ADD_1`, `_FP_FRAC_SUB_1`, `_FP_FRAC_DEC_1`, `_FP_FRAC_CLZ_1`, `_FP_FRAC_NEGP_1`, `_FP_FRAC_ZEROP_1`, overflow helpers, equality, greater-than, and greater-or-equal tests.
- Raw constants: `_FP_ZEROFRAC_1`, `_FP_MINFRAC_1`, and `_FP_MAXFRAC_1`.
- Raw native conversion: `_FP_UNPACK_RAW_1`, `_FP_UNPACK_RAW_1_P`, `_FP_PACK_RAW_1`, and `_FP_PACK_RAW_1_P`.
- Arithmetic meat: `_FP_MUL_MEAT_1_imm`, `_FP_MUL_MEAT_1_wide`, `_FP_MUL_MEAT_1_hard`, `_FP_DIV_MEAT_1_imm`, `_FP_DIV_MEAT_1_udiv_norm`, `_FP_DIV_MEAT_1_udiv`, and `_FP_SQRT_MEAT_1`.
- Integer and format conversion: `_FP_FRAC_ASSEMBLE_1`, `_FP_FRAC_DISASSEMBLE_1`, and `_FP_FRAC_CONV_1_1`.

## Control Flow

Most operations expand to direct manipulation of a single variable named `X##_f`. Left shifts include a special case for compile-time shift-by-one to use addition. Sticky right shift preserves rounding information by OR-ing the least significant bit when any shifted-out bits were nonzero.

Raw unpack creates or dereferences a format-specific union, then copies fraction, exponent, and sign fields into soft-fp variables. Raw pack reverses that process. Multiplication has three variants: immediate native multiplication when wide enough, a supplied one-word-by-one-word-to-two-word primitive, or a manual half-word decomposition. Division variants shift the numerator based on operand order, use a supplied division primitive or `udiv_qrnnd`, and OR a sticky bit when the remainder is nonzero. Square root iterates bit-by-bit, updating remainder, trial sum, result, round, and sticky bits.

## Dependencies

The header depends on `_FP_W_TYPE`, `_FP_WS_TYPE`, `_FP_W_TYPE_SIZE`, `_FP_WORK_ROUND`, `_FP_WORK_STICKY`, `_FP_WFRACBITS_*`, `_FP_WFRACXBITS_*`, `_FP_OVERFLOW_*`, `__FP_CLZ`, two-word helpers used by wide multiplication, and low-level primitives such as `udiv_qrnnd` where selected. Raw pack/unpack relies on format-specific `union _FP_UNION_<fs>` definitions.

## Integration Points

One-word-capable format headers route their `FP_*` operations through these macros when the target word size can hold the working fraction. `double.h` uses this backend for double precision on `_FP_W_TYPE_SIZE >= 64`. Other soft-fp operation headers interoperate with this one for conversions and widened multiplication.

## Risks

- Shift counts must be valid for the configured word size; macro misuse can produce undefined C shifts.
- Sticky-bit behavior is central to correct rounding and is easy to break with simplification.
- The macro naming convention requires caller variables with exact suffixes such as `_f`, `_e`, `_s`, and `_c`.
- Some multiplication/division variants require target-provided primitives; selecting an unavailable primitive breaks the build.
- Raw pack/unpack inherits all bitfield and aliasing assumptions from the format-specific union.

## Test/Build Signals

Build tests should compile a format that uses the one-word backend and exercise each selected multiplication/division variant for the target. Behavioral tests should cover normalization after multiply, quotient/remainder sticky behavior after divide, square-root rounding, raw pack/unpack round trips, integer assembly/disassembly, and one-word-to-one-word conversion for NaN and non-NaN operands.
