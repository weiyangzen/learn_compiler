# Research: sources/gcc/libquadmath/printf/cmp.c

## Purpose
This file implements `mpn_cmp`, a basic lexicographic comparison for equal-length limb vectors representing natural numbers.

## Important APIs/Data Structures
- `int mpn_cmp (mp_srcptr op1_ptr, mp_srcptr op2_ptr, mp_size_t size)`.
- GMP limb types from `gmp-impl.h`.

## Control Flow
1. Start at the most significant limb (`size - 1`) and move downward.
2. Compare the corresponding limbs.
3. If a difference is found, jump to `diff` and return `1` or `-1` based on the larger limb.
4. If all limbs match, return `0`.

## Dependencies
- `<config.h>`
- `gmp-impl.h`

## Integration Points
- Used by `divrem.c` during quotient estimation and correction.
- Also used in Karatsuba multiplication (`mul_n.c`) to determine the signs of half-size differences.

## Risks
- The loop uses signed `mp_size_t` and decrements to zero; type changes would need careful review.
- The comment explicitly warns against expressing the return value as subtraction because of signed overflow risk.
- The function assumes equal sizes even though the comment text mentions two-operand comparison more generally.

## Test/Build Signals
- Build signal: minimal.
- Functional signal: cover equal operands, differences only in low limbs, and differences only in the most significant limb.
- Integration signal: wrong comparison results would corrupt quotient correction in division and sign handling in Karatsuba multiplication.
