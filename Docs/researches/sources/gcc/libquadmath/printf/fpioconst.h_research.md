# Research: sources/gcc/libquadmath/printf/fpioconst.h

## Purpose
This header declares the constant tables and metadata used by libquadmath’s mpn-based floating-point/decimal conversion code. It also defines size and offset macros that depend on quad-precision format limits and limb width.

## Important APIs/Data Structures
- `#define FLT128_MAX_10_EXP_LOG 12`
- `#define FPIOCONST_POW10_ARRAY_SIZE ...`: chosen from quad-precision range assumptions.
- `extern const mp_limb_t __tens[]`
- `struct mp_power` with fields:
  - `arrayoff`
  - `arraysize`
  - `p_expo`
  - `m_expo`
- `extern const struct mp_power _fpioconst_pow10[...]`
- `_FPIO_CONST_OFFSET`: compensates for packing details that differ between 32-bit and 64-bit limb arrays.

## Control Flow
This is a declaration header, so runtime control flow is absent. Compile-time control flow selects:
1. how many precomputed powers of ten are required;
2. the limb-width-specific offset constant used by consumers.

## Dependencies
- `<float.h>`
- `<math.h>`
- `mp_limb_t` and `mp_size_t` from `gmp-impl.h` via includers

## Integration Points
- Included by `fpioconst.c` and any conversion code that indexes the precomputed power tables.
- The `struct mp_power` metadata is the public internal contract for locating the right table slices inside `__tens`.

## Risks
- The comments note that some constants really belong in `<float.h>`; this header duplicates IEEE assumptions that could diverge from exotic targets.
- Consumers depend on `_FPIO_CONST_OFFSET` matching the actual packing in `fpioconst.c`.
- `FPIOCONST_POW10_ARRAY_SIZE` is range-sensitive; wrong sizing can lead either to wasted work or missing constants for extreme conversions.

## Test/Build Signals
- Build signal: mismatches between this header and `fpioconst.c` usually appear as linker or array-bound issues in dependent code.
- Functional signal: end-to-end parse/format tests for very large and very small `__float128` exponents are the best validation.
- Portability signal: 32-bit-limb and 64-bit-limb builds should both be exercised.
