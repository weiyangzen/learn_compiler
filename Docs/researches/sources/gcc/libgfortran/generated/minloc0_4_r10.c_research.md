# Research: sources/gcc/libgfortran/generated/minloc0_4_r10.c

## Purpose
- This generated unit implements full-array `MINLOC` for `REAL(10)` source arrays and returns one-based coordinates as `INTEGER(4)`.
- It exports `minloc0_4_r10`, `mminloc0_4_r10`, and `sminloc0_4_r10`.

## Important APIs/Data Structures
- `gfc_array_r10 *array` is the descriptor over `GFC_REAL_10` elements.
- `gfc_array_i4 *retarray` becomes a rank-length vector of `GFC_INTEGER_4` coordinates.
- `count[]`, `extent[]`, `sstride[]`, and `mstride[]` encode the generated multidimensional walk.
- The floating-point template optionally uses `GFC_REAL_10_QUIET_NAN`, `GFC_REAL_10_INFINITY`, and `GFC_REAL_10_HUGE`.

## Control Flow
- The routines validate rank, allocate or check `retarray`, and return zeros immediately for empty extents.
- `minloc0_4_r10` seeds `minval` from infinity or huge, performs an optional fast-start block for quiet-NaN-aware initialization, and updates coordinates on smaller values. `back` changes ties from first to last hit.
- `mminloc0_4_r10` normalizes the logical mask, starts from an all-zero destination, and only considers true mask positions.
- `sminloc0_4_r10` handles scalar logical masks without building a temporary descriptor.

## Dependencies
- `libgfortran.h` provides descriptor access, runtime helpers, NaN/infinity macros, mask conversion, and exported prototypes.
- `<assert.h>` is a template include with no active assertion in the function bodies.
- The file only builds when `HAVE_GFC_REAL_10` and `HAVE_GFC_INTEGER_4` are set.

## Integration Points
- Lowered full-array `MINLOC` over `REAL(10)` values targets these helpers when the result kind is default integer.
- The routines share the same descriptor ABI and allocation contract used by other libgfortran reductions.
- Their generated origin means bug triage should compare behavior with neighboring `minloc0_4_r*` files rather than treating this file as bespoke code.

## Risks
- The masked floating-point `back` loop shows the same suspicious lack of visible `mbase` advancement inside the inner scan, which could misapply the mask after the first winning element.
- NaN-sensitive initialization is hidden behind template macros, so platform-specific floating-point behavior may differ subtly across targets.
- Handwritten pointer iteration across arbitrary strides is efficient but brittle.

## Test/Build Signals
- `export_proto` establishes the three symbols as part of the runtime ABI.
- Good tests should cover NaNs, infinities, duplicate minima, masked reductions with no selected elements, and non-contiguous sections.
- `REAL(10)` support is target-specific, so both compile coverage and runtime coverage can be sparse.
