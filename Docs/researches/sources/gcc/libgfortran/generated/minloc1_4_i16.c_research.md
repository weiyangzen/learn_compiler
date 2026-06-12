# Research: sources/gcc/libgfortran/generated/minloc1_4_i16.c

## Purpose
Generated libgfortran implementation of `MINLOC` for `INTEGER(16)` arrays, returning `INTEGER(4)` indices for the reduced dimension. The file covers unmasked, array-masked, and scalar-masked forms.

## Important APIs/Data Structures
- Entry points: `minloc1_4_i16`, `mminloc1_4_i16`, `sminloc1_4_i16`.
- Descriptors: `gfc_array_i16` source, `gfc_array_i4` result, `gfc_array_l1` mask, and per-dimension `index_type` work arrays.
- Runtime helpers: `GFC_DESCRIPTOR_RANK/EXTENT/STRIDE`, `GFC_DIMENSION_SET`, `GFC_DESCRIPTOR_SIZE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.
- Numeric state: `GFC_INTEGER_16 minval`, `GFC_INTEGER_4 result`, and masked-path `result2` when `GFC_INTEGER_16_QUIET_NAN` is defined.

## Control Flow
- `minloc1_4_i16` validates `DIM`, builds the result descriptor shape without the reduced axis, allocates the result buffer if missing, and iterates remaining slices with `count[]`.
- The inner scan advances by the reduced-dimension stride, updates the current minimum, and switches tie behavior on `back`.
- `mminloc1_4_i16` converts logical masks of supported storage widths to logical(1) byte addressing, checks mask extents under bounds checking, and returns zero if a slice has no true mask bits.
- `sminloc1_4_i16` delegates to the unmasked routine for true or absent scalar masks and otherwise zero-fills the result array.

## Dependencies
- Compiles only under `HAVE_GFC_INTEGER_16` and `HAVE_GFC_INTEGER_4`.
- Depends on `libgfortran.h` and `<assert.h>`.
- Uses target feature macros such as `GFC_INTEGER_16_INFINITY/HUGE` and `GFC_INTEGER_16_QUIET_NAN`.

## Integration Points
- Exported for libgfortran's ABI surface that implements lowered `MINLOC` intrinsics.
- Fits the same generated template as other numeric `minloc1_4_*` files, with only type substitutions for the source element kind.
- Runtime descriptor checks make it sensitive to the correctness of front-end generated array descriptors.

## Risks
- `INTEGER(16)` support is platform-sensitive, so missing or inconsistent target macros can affect availability and edge-case behavior.
- The masked numeric path contains extra NaN-oriented fallback logic, which is easy to overlook when debugging semantic differences.
- Result values remain `INTEGER(4)`, so callers wanting a wider location kind must bind to a different generated specialization.

## Test/Build Signals
- Build success is determined by the feature guard and symbol export of the three entry points.
- Runtime checks report invalid `DIM`, incorrect result rank, unsupported logical mask sizes, and optional extent mismatches.
- No direct tests exist in this file; confidence comes from generated-code consistency and libgfortran regression coverage.
