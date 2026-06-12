# Research: sources/gcc/libgfortran/generated/minloc1_4_m8.c

## Purpose
Generated libgfortran implementation of `MINLOC` for `gfc_array_m8` unsigned integer arrays, returning `INTEGER(4)` positions. It includes unmasked, array-masked, and scalar-masked entry points.

## Important APIs/Data Structures
- Entry points: `minloc1_4_m8`, `mminloc1_4_m8`, `sminloc1_4_m8`.
- Descriptors: `gfc_array_m8` source, `gfc_array_i4` result, `gfc_array_l1` mask, and `index_type` work arrays.
- Runtime helpers: `GFC_DESCRIPTOR_RANK/EXTENT/STRIDE`, `GFC_DIMENSION_SET`, `GFC_DESCRIPTOR_SIZE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.
- Numeric state: `GFC_UINTEGER_8 minval`, `GFC_INTEGER_4 result`, and quiet-NaN fallback `result2` in the masked path.

## Control Flow
- `minloc1_4_m8` validates `DIM`, computes result extents without the reduced axis, allocates `retarray` if necessary, and iterates remaining slices with explicit counters.
- The inner scan walks the reduced dimension by descriptor stride and updates the answer on strict or non-strict comparisons depending on `back`.
- `mminloc1_4_m8` normalizes array-mask storage, restricts comparisons to true mask elements, and emits zero when a slice has no eligible element.
- `sminloc1_4_m8` forwards to the unmasked implementation for true or missing scalar masks and otherwise writes zero everywhere in the result.

## Dependencies
- Compiles only under `HAVE_GFC_UINTEGER_8` and `HAVE_GFC_INTEGER_4`.
- Depends on `libgfortran.h` and `<assert.h>`.
- Uses `GFC_UINTEGER_8_INFINITY/HUGE` and optional `GFC_UINTEGER_8_QUIET_NAN` macros.

## Integration Points
- Exported for libgfortran callers implementing `MINLOC` over 8-byte unsigned arrays.
- Shares the generated reduction template used by the rest of the `minloc1_4_*` numeric family.
- Participates in shared runtime bounds and descriptor validation.

## Risks
- Wide unsigned source data still maps to 4-byte indices in this specialization.
- Any change to the template's mask or tie-breaking logic must be replicated across sibling generated files.
- Unsupported logical mask sizes fail at runtime rather than at compile time.

## Test/Build Signals
- Build signal is controlled by the feature macros and successful export of the three symbols.
- Runtime checks cover bad `DIM`, result-rank errors, mask-size rejection, and optional extent mismatches.
- No file-local tests are present.
