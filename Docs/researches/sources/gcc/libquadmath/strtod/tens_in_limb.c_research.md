# Research: sources/gcc/libquadmath/strtod/tens_in_limb.c

## Purpose
Defines a small lookup table of powers of ten that fit in a single GMP limb, used to batch decimal-digit ingestion efficiently.

## Important APIs/data structures
- Macros:
  - `MAX_DIG_PER_LIMB`
  - `MAX_FAC_PER_LIMB`
- Exported hidden array:
  - `const mp_limb_t __quadmath_tens_in_limb[MAX_DIG_PER_LIMB + 1]`

## Control flow
- No runtime control flow beyond static data initialization.
- Compile-time branches select the correct table and limits for 32-bit or 64-bit limbs.

## Dependencies
- `config.h`
- `../printf/gmp-impl.h`

## Integration points
- Consumed by `strtod_l.c` through `_tens_in_limb` for `str_to_mpn` digit packing.
- Encodes the batching granularity for decimal parsing performance.

## Risks
- Table contents and `MAX_DIG_PER_LIMB` must stay synchronized; a mismatch would silently corrupt parsed values.
- Only 32-bit and 64-bit limbs are supported.

## Test/build signals
- Parser tests covering large decimal inputs indirectly verify this table.
- Unsupported limb widths fail at compile time.
