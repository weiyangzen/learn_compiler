# Research: sources/gcc/libgfortran/generated/maxloc1_8_i1.c

## Purpose
This generated runtime specialization implements `MAXLOC` for `INTEGER(1)` source arrays and `INTEGER(8)` result indices. It provides the plain reduction, array-mask reduction, and scalar-mask wrapper for reductions along one dimension.

## Important APIs/Data Structures
- Exported entry points: `maxloc1_8_i1`, `mmaxloc1_8_i1`, `smaxloc1_8_i1`.
- Array descriptors: `gfc_array_i1` for the source, `gfc_array_i8` for the result, `gfc_array_l1` for array masks.
- Descriptor metadata and allocation helpers: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DIMENSION_SET`, `xmallocarray`.
- Runtime validation helpers: `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.
- Core reduction state: `count[]`, `extent[]`, `sstride[]`, `dstride[]`, `mstride[]`, `len`, `delta`, `mdelta`.

## Control Flow
- `maxloc1_8_i1` validates the 1-based `DIM` argument, derives the reduced shape, allocates or checks the result descriptor, then walks all slices outside the reduced dimension.
- Each slice scans `INTEGER(1)` values, seeded from the minimum representable sentinel (`-HUGE-1` when no infinity macro exists). `back` changes tie handling from first-max to last-max selection.
- `mmaxloc1_8_i1` handles `mask == NULL` by delegation, otherwise converts the logical mask to byte-addressable form, enforces extent compatibility in bounds-checking builds, and reduces only over true mask entries.
- `smaxloc1_8_i1` is a scalar-mask shortcut: true or absent masks reuse `maxloc1_8_i1`, while false masks produce a correctly shaped result filled with zero indices.

## Dependencies
- Includes `libgfortran.h` and `<assert.h>`.
- Compiles only when `HAVE_GFC_INTEGER_1` and `HAVE_GFC_INTEGER_8` are present.
- Relies on libgfortran descriptor semantics, allocation, logical-mask adaptation, and runtime error paths.

## Integration Points
- Selected by compiler lowering for `MAXLOC` on `INTEGER(1)` arrays when the intrinsic result kind is `INTEGER(8)`.
- The masked entry points embody Fortran `MASK=` semantics without requiring callers to build the reduced output themselves.
- Uses the shared libgfortran descriptor ABI, so it must stay consistent with the front end’s descriptor construction.

## Risks
- Generated duplication means algorithmic regressions would likely affect other integer MAXLOC variants too.
- The implementation trusts descriptor internals after validation; corrupted strides or base addresses would still compromise correctness.
- The NaN-style conditional code is template-driven and mostly irrelevant for ordinary integers, but it still adds macro-conditioned paths that increase maintenance complexity.

## Test/Build Signals
- `export_proto(...)` indicates these are public libgfortran runtime hooks.
- Runtime checks validate `DIM`, return rank, return extents, and array-mask extent equality when bounds checking is enabled.
- There are no in-file tests; the main signals are compile-time type guards and the explicit error paths embedded in the runtime implementation.
