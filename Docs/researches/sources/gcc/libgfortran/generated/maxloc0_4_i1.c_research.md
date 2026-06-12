# Research: sources/gcc/libgfortran/generated/maxloc0_4_i1.c

## Purpose
Implements MAXLOC for `INTEGER(1)` arrays with the result subscripts stored in `INTEGER(4)`. It provides the unmasked scan, array-mask scan, and scalar-mask wrapper used by libgfortran's generated MAXLOC dispatch.

## Important APIs/Data Structures
- Entry points: `maxloc0_4_i1`, `mmaxloc0_4_i1`, `smaxloc0_4_i1`.
- Descriptors: `gfc_array_i1` source, `gfc_array_i4` destination, `gfc_array_l1` mask.
- Traversal state: `count[]`, `extent[]`, `sstride[]`, `mstride[]`, `dstride`, `base`, `mbase`, and `maxval` of type `GFC_INTEGER_1`.
- Runtime helpers: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DIMENSION_SET`, `xmallocarray`, `runtime_error`, `bounds_iforeach_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.

## Control Flow
- Rejects rank-0 descriptors, allocates the result vector lazily, and returns zeros if any source extent is empty.
- The unmasked path initializes result slots to one and walks the array with explicit counter/stride arithmetic; `back` switches ties from first-match (`>`) to last-match (`>=`).
- `maxval` is bootstrapped from `-GFC_INTEGER_1_INFINITY` or `(-GFC_INTEGER_1_HUGE-1)` depending on platform macros.
- `mmaxloc0_4_i1` falls back to `maxloc0_4_i1` for `mask == NULL`; otherwise it converts arbitrary logical-kind masks to `LOGICAL(1)`, keeps the result zeroed until a masked element qualifies, and skips unmasked positions.
- `smaxloc0_4_i1` calls the unmasked worker when the scalar mask is true and otherwise writes an all-zero result.

## Dependencies
- Compile-time gated by `#if defined(HAVE_GFC_INTEGER_1) && defined(HAVE_GFC_INTEGER_4)`.
- Depends on `libgfortran.h`; `assert.h` is included by the generated template but does not drive the core algorithm.
- Carries the template's `QUIET_NAN` bootstrap branch, even though the primary comparison domain is integer data.

## Integration Points
- `export_proto` exposes the symbol trio to the rest of libgfortran after front-end lowering chooses the `INTEGER(1) -> INTEGER(4)` specialization.
- Uses the shared descriptor ABI, so callers must pass valid strides, extents, and mask shapes.

## Risks
- The algorithm is duplicated across many generated files, so a template defect can propagate to multiple kinds.
- With bounds checking disabled, descriptor or mask shape mismatches depend on caller correctness.
- Tie behavior is entirely controlled by `back`; passing the wrong flag changes Fortran-visible semantics.

## Test/Build Signals
- No file-local tests are present.
- Build participation is indicated by the `HAVE_GFC_*` guard pair and the exported MAXLOC symbols.
- Runtime signals are rank checks, optional bounds/mask extent checks, and the explicit zero result for empty extents or false scalar masks.
