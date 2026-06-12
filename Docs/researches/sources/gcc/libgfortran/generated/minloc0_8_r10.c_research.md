# Research: sources/gcc/libgfortran/generated/minloc0_8_r10.c

## Purpose
- This generated source implements full-array `MINLOC` for `REAL(10)` arrays and returns one-based coordinates as `INTEGER(8)`.
- It exports `minloc0_8_r10`, `mminloc0_8_r10`, and `sminloc0_8_r10`.

## Important APIs/Data Structures
- `gfc_array_r10 *array` describes `GFC_REAL_10` source storage.
- `gfc_array_i8 *retarray` stores a rank-length vector of `GFC_INTEGER_8` coordinates.
- Floating sentinels such as `GFC_REAL_10_INFINITY`, `GFC_REAL_10_HUGE`, and optional `GFC_REAL_10_QUIET_NAN` govern initialization.
- The generated walker uses `count[]`, `extent[]`, `sstride[]`, and `mstride[]` to traverse arbitrary descriptor layouts.

## Control Flow
- All entry points validate rank, allocate or validate the output descriptor, and zero-return on empty extents.
- `minloc0_8_r10` scans for the smallest `REAL(10)` value, including an optional quiet-NaN bootstrap block, and uses `back` to pick first or last equal minima.
- `mminloc0_8_r10` adds logical array masking and keeps the result zeroed when no masked candidate exists.
- `sminloc0_8_r10` handles scalar masks as a lightweight wrapper.

## Dependencies
- `libgfortran.h` provides descriptors, runtime allocation/error helpers, floating sentinels, mask conversion, and exported prototypes.
- `<assert.h>` is a template include only.
- Compilation requires `HAVE_GFC_REAL_10 && HAVE_GFC_INTEGER_8`.

## Integration Points
- Lowered `MINLOC` over `REAL(10)` arrays with 8-byte integer locations resolves to these symbols.
- The output descriptor contract is shared with other libgfortran reduction entry points.
- This file is the `INTEGER(8)`-result counterpart to `minloc0_4_r10.c`, with identical control structure but a wider destination element type.

## Risks
- The masked numeric `BACK` loop appears to advance only `base` during the inner scan, making mask alignment the first issue to verify.
- Floating-point edge cases depend on target-specific support for `REAL(10)` and the associated macro definitions.
- Handwritten pointer traversal is compact but non-trivial to reason about during debugging.

## Test/Build Signals
- `export_proto` marks all three symbols as runtime-visible helpers.
- Useful coverage should include NaNs, infinities, masks, duplicate minima, and non-contiguous arrays.
- `REAL(10)` availability is target-specific, so this specialization may compile and run in fewer environments than `REAL(4)` or `REAL(8)` variants.
