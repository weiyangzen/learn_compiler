# Research: sources/linux/include/math-emu/op-8.h

## Purpose

This header provides the minimal eight-word fraction support needed by the four-word soft-fp backend. It is not a full arithmetic backend; it supplies declaration, high/low/word accessors, and shift operations for temporary eight-word products.

## Important APIs/Data Structures

- `_FP_FRAC_DECL_8(X)`: declares an eight-element `_FP_W_TYPE X##_f[8]` array.
- `_FP_FRAC_HIGH_8(X)` and `_FP_FRAC_LOW_8(X)`: access the most and least significant words.
- `_FP_FRAC_WORD_8(X, w)`: indexes a specific word.
- `_FP_FRAC_SLL_8(X, N)`: left-shifts an eight-word fraction by a variable bit count.
- `_FP_FRAC_SRL_8(X, N)`: right-shifts an eight-word fraction without sticky information.
- `_FP_FRAC_SRS_8(X, N, size)`: right-shifts an eight-word fraction and sets the low bit if any discarded bit was nonzero.

## Control Flow

The shift macros split the requested shift into a whole-word skip and an intra-word shift. Left shift walks from high words down toward low words to avoid overwriting source data before it is consumed, then clears low vacated words. Right shift walks from low words upward and clears high vacated words. Sticky right shift first accumulates whether any skipped/discarded bits are nonzero, performs the same right-shift movement, clears vacated words, and then ORs the sticky result into `X##_f[0]`.

## Dependencies

The header depends on `_FP_W_TYPE`, `_FP_I_TYPE`, and `_FP_W_TYPE_SIZE` from the surrounding soft-fp environment. It has no includes of its own and expects callers to provide valid macro arguments with the standard `X##_f` naming convention.

## Integration Points

`op-4.h` uses this file for eight-word intermediate products when multiplying four-word fractions. The word accessor macro lets four-word multiplication accumulate partial products into `_z_f[0]` through `_z_f[7]` without needing a separate structure type.

## Risks

- The `size` parameter of `_FP_FRAC_SRS_8` is unused, so callers may assume a constraint is enforced when it is not.
- Shift counts must remain within the expected range for an eight-word temporary; out-of-range counts can index beyond the array.
- Sticky-right-shift correctness is critical for final rounding after wide multiplication.
- This is intentionally partial support; code expecting add/subtract/compare operations for eight-word fractions will not find them here.

## Test/Build Signals

Build signals include successful compilation of four-word multiplication paths that include this header. Focused tests should verify left, right, and sticky-right shifts for zero, one-bit, word-sized, multi-word, and near-width counts, especially that discarded low bits correctly set `X##_f[0] & 1` after `_FP_FRAC_SRS_8`.
