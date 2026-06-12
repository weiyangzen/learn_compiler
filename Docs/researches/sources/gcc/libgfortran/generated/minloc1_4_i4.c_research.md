# Research: sources/gcc/libgfortran/generated/minloc1_4_i4.c

## Purpose
Generated libgfortran implementation of `MINLOC` for `INTEGER(4)` arrays, producing `INTEGER(4)` location results over a chosen dimension. It exposes unmasked, array-masked, and scalar-masked entry points.

## Important APIs/Data Structures
- Entry points: `minloc1_4_i4`, `mminloc1_4_i4`, `sminloc1_4_i4`.
- Descriptors: `gfc_array_i4` for both source and result, plus `gfc_array_l1` for array masks.
- Shared runtime helpers: `GFC_DESCRIPTOR_RANK/EXTENT/STRIDE`, `GFC_DIMENSION_SET`, `GFC_DESCRIPTOR_SIZE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.
- Numeric state: `GFC_INTEGER_4 minval`, `GFC_INTEGER_4 result`, and masked-path `result2` under `GFC_INTEGER_4_QUIET_NAN`.

## Control Flow
- `minloc1_4_i4` validates `DIM`, computes result extents by removing the reduction axis, allocates or validates `retarray`, and iterates outer slices with `count[]`.
- The inner loop scans the reduced dimension using descriptor strides and uses `<` or `<=` depending on `back`.
- `mminloc1_4_i4` rewrites logical masks to byte-addressable logical(1) access, verifies equal extents when bounds checking is active, and returns zero for slices with no true mask elements.
- `sminloc1_4_i4` fast-paths to the unmasked routine when the scalar mask is true or absent, and otherwise zero-fills the result.

## Dependencies
- Compiles under `HAVE_GFC_INTEGER_4` and `HAVE_GFC_INTEGER_4`.
- Depends on `libgfortran.h` and `<assert.h>`.
- Uses target feature macros like `GFC_INTEGER_4_INFINITY/HUGE` and `GFC_INTEGER_4_QUIET_NAN`.

## Integration Points
- Exported for the libgfortran ABI that backs lowered `MINLOC` calls on default integer arrays.
- Represents the most direct integer specialization because both source values and result indices use 4-byte integer storage.
- Relies on front-end supplied descriptors and optional runtime bounds checking for safety.

## Risks
- Because source and result share the same kind, debugger inspection can blur the distinction between data and returned indices.
- The generated masked path contains extra fallback logic that is easy to break if hand-edited.
- Any discrepancy in descriptor stride or extent metadata propagates directly into slice traversal.

## Test/Build Signals
- Build success depends on the feature guard and export of the three entry points.
- Runtime signals include `DIM` validation, return-rank validation, mask-size rejection, and optional extent checks.
- The file itself has no dedicated tests and is expected to be covered by libgfortran intrinsic regressions.
