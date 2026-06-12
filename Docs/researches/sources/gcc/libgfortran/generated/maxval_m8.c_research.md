# Research: sources/gcc/libgfortran/generated/maxval_m8.c

## Purpose
Implements `MAXVAL` reductions along `DIM` for unsigned `GFC_UINTEGER_8` arrays.

## Important APIs/data structures
- Exported entry points: `maxval_m8`, `mmaxval_m8`, `smaxval_m8`.
- Uses `gfc_array_m8` for source/result descriptors and `gfc_array_l1` for masks.
- Per-slice traversal uses descriptor-driven count and stride arrays.
- The empty/all-false default is zero unless an unsigned infinity macro overrides initialization.

## Control flow
- `maxval_m8` validates the requested dimension, allocates or checks the reduced-rank destination array, and performs slice-by-slice unsigned maximum reduction.
- `mmaxval_m8` adds mask normalization and only updates the running maximum when the corresponding mask value is true.
- `smaxval_m8` handles scalar false masks by allocating/validating the output shape and filling all destinations with zero.

## Dependencies
- `libgfortran.h` for descriptors, allocation, runtime errors, bounds checks, and mask helpers.
- Build guard: `#if defined(HAVE_GFC_UINTEGER_8) && defined(HAVE_GFC_UINTEGER_8)`.

## Integration points
- Used by the libgfortran runtime for `MAXVAL` on 64-bit unsigned storage kinds.
- Shares its generator pattern with the other `maxval_m*` specializations.

## Risks
- Zero is both normal data and the empty-selection fallback.
- Shared-template conditional logic can make the true behavior less obvious to maintainers.
- Noncontiguous descriptor strides are handled manually and deserve targeted testing.

## Test/build signals
- No local tests are present.
- Build inclusion depends on unsigned kind-8 support.
- Valuable regression cases are all-false masks, noncontiguous slices, and outputs allocated by the routine versus provided by the caller.
