# Research: sources/gcc/libgfortran/generated/maxloc1_4_i2.c

## Purpose
This generated translation unit implements `MAXLOC` for `gfc_array_i2` inputs with `gfc_array_i4` results. It is the signed `INTEGER(2)` variant used when a Fortran `MAXLOC` call reduces along a dimension and may supply `BACK` and `MASK`.

## Important APIs/data structures
- `maxloc1_4_i2(...)` handles the unmasked reduction.
- `mmaxloc1_4_i2(...)` handles logical array masks.
- `smaxloc1_4_i2(...)` handles scalar logical masks.
- `gfc_array_i2` and `gfc_array_i4` descriptors are manipulated through `GFC_DESCRIPTOR_RANK/EXTENT/STRIDE` and `GFC_DIMENSION_SET`.
- Internal iteration uses `count`, `extent`, `sstride`, `dstride`, and `mstride`.

## Control flow
The main reducer validates the `DIM` argument, converts it to zero-based form, determines the reduced-axis extent and stride, and allocates the result if the caller did not provide storage. It then scans each outer slice, initializing `maxval` from the smallest representable `GFC_INTEGER_2` value and updating the one-based `result` index according to `back ? >= : >`. Empty reductions produce zero. The masked reducer either delegates directly when the mask is null or converts the mask descriptor to `GFC_LOGICAL_1`, checks extents in bounds-checking mode, searches for the first eligible element, and then continues comparison only where the mask is true. The scalar-mask wrapper emits zeros for the entire output when a false scalar mask is supplied.

## Dependencies
The file depends on `libgfortran.h` and `assert.h`, guarded by `HAVE_GFC_INTEGER_2` and `HAVE_GFC_INTEGER_4`. It calls `runtime_error`, `xmallocarray`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, and reads `compile_options.bounds_check`. Generated `GFC_INTEGER_2_QUIET_NAN` blocks remain present from the shared template even though they are usually inactive.

## Integration points
The runtime exports `maxloc1_4_i2`, `mmaxloc1_4_i2`, and `smaxloc1_4_i2`. The Fortran frontend selects these symbols for `MAXLOC` on `INTEGER(2)` arrays that require four-byte location results.

## Risks
The file's logic is repetitive by construction, so maintenance usually happens in the generator rather than here; direct edits would be risky. Shape validation only becomes strict when bounds checking is enabled. The false scalar-mask path intentionally bypasses source access, which can hide source descriptor issues in that branch. `BACK` semantics depend on a single comparison operator change and should be tested explicitly.

## Test/build signals
Compilation is conditional on kind support and there is no local driver. Good regression coverage would include negative and positive mixed values, ties under both `BACK` settings, all-false masks, empty source extents, and mismatch detection for caller-provided result descriptors when bounds checking is on.
