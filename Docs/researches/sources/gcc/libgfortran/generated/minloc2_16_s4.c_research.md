# Research: sources/gcc/libgfortran/generated/minloc2_16_s4.c

## Purpose
This generated runtime unit implements scalar `MINLOC` over one-dimensional wide-character arrays (`GFC_UINTEGER_4` elements), returning an `INTEGER(16)` location. It includes plain, array-masked, and scalar-masked entry points.

## Important APIs/data structures
- Exported symbols:
  - `minloc2_16_s4`
  - `mminloc2_16_s4`
  - `sminloc2_16_s4`
- Local helper:
  - `compare_fcn(const GFC_UINTEGER_4 *a, const GFC_UINTEGER_4 *b, gfc_charlen_type n)`
- Core types/helpers:
  - `gfc_array_s4`, `gfc_array_l1`
  - `GFC_INTEGER_16`
  - `gfc_charlen_type`
  - descriptor extent/stride/size accessors
  - `GFOR_POINTER_TO_L1`, `internal_error`, `memcmp`, `memcmp_char4`

## Control flow
- `minloc2_16_s4` handles only rank-1 scanning logic, so there is no descriptor allocation or multidimensional cursor state.
- It returns `0` for empty arrays, otherwise scans every character element in order and tracks the 1-based index of the lexicographically smallest string.
- The `back` flag governs tie updates through `<=` versus `<`.
- `mminloc2_16_s4` normalizes the logical mask, finds the first true mask element to seed the comparison state, and returns `0` if the mask selects nothing.
- It then continues scanning masked-in elements and updates the stored location when a smaller or tie-equal element should win.
- `sminloc2_16_s4` delegates to the unmasked helper for true masks and returns `0` for false masks.

## Dependencies
- Requires `HAVE_GFC_UINTEGER_4` and `HAVE_GFC_INTEGER_16`.
- Depends on `string.h`, libgfortran’s `memcmp_char4`, and descriptor/mask helpers from `libgfortran.h`.
- Optional `HAVE_GFC_LOGICAL_16` expands accepted mask widths.

## Integration points
- Used when `MINLOC` on a rank-1 `CHARACTER(KIND=4)` array returns a scalar `INTEGER(16)` location.
- Shares the compact scalar-return structure of the other `minloc2_*` files.
- Integrates with the same logical mask normalization path used elsewhere in libgfortran intrinsics.

## Risks
- The `maxval` variable name in the masked routine is semantically misleading because it holds the current minimum candidate.
- Character comparison depends on correct `len` propagation and wide-character storage assumptions.
- Unsupported logical mask widths trigger `internal_error`.
- Because this is generated code, maintenance should focus on the generator template rather than ad hoc local changes.

## Test/build signals
- Good validation signals:
  - scalar `MINLOC` over `CHARACTER(KIND=4)` rank-1 arrays,
  - `BACK` tie behavior,
  - array masks with all-false and sparse true entries,
  - scalar false-mask returns,
  - builds on targets with `INTEGER(16)` support.
