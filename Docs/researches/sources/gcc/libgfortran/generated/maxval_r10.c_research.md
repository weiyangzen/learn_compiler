# Research: sources/gcc/libgfortran/generated/maxval_r10.c

## Purpose
Implements dimension-reducing `MAXVAL` for `REAL(10)` arrays, returning a reduced-rank `REAL(10)` result array.

## Important APIs/data structures
- Exported entry points: `maxval_r10`, `mmaxval_r10`, `smaxval_r10`.
- Uses `gfc_array_r10` for source and result descriptors and `gfc_array_l1` for masks.
- Result initialization uses `-GFC_REAL_10_INFINITY` when available, otherwise `-GFC_REAL_10_HUGE`.
- The generated template includes optional `GFC_REAL_10_QUIET_NAN` handling to preserve NaN semantics in both masked and unmasked paths.

## Control flow
- `maxval_r10` validates `DIM`, builds or checks the reduced-rank result descriptor, and scans each slice for the maximum real value.
- `mmaxval_r10` normalizes mask access, tracks whether any masked element exists, and distinguishes all-false-mask slices from masked slices that encounter only NaN-like values when the quiet-NaN macro is enabled.
- `smaxval_r10` delegates on true scalar masks; on false scalar masks it still allocates/validates the destination shape and fills every result element with `-GFC_REAL_10_HUGE`.

## Dependencies
- `libgfortran.h` for descriptors, allocation, bounds checks, runtime errors, and mask conversion.
- Build guard: `#if defined(HAVE_GFC_REAL_10) && defined(HAVE_GFC_REAL_10)`.

## Integration points
- Used by lowered Fortran `MAXVAL` on extended-precision real arrays with `DIM`.
- Follows the same descriptor-based reduction ABI as the integer variants, but with extra NaN-aware control flow.

## Risks
- NaN handling is macro-dependent, so behavior can vary across targets and build configurations.
- The masked path’s `non_empty_p` distinction is subtle but important for empty-selection semantics.
- Scalar false masks return `-HUGE`, not NaN or zero, which is intrinsic-specific behavior callers must expect.

## Test/build signals
- No standalone tests are embedded in the file.
- Build participation depends on target support for `REAL(10)`.
- High-value regression cases include NaN-containing slices, all-false masks, false scalar masks, and preallocated destination descriptors under bounds checking.
