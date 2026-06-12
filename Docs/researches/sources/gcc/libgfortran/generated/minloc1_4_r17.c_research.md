# Research: sources/gcc/libgfortran/generated/minloc1_4_r17.c

## Purpose
Generated libgfortran implementation of `MINLOC` for `REAL(17)` arrays, returning `INTEGER(4)` indices for the reduced dimension. It provides unmasked, array-masked, and scalar-masked variants.

## Important APIs/Data Structures
- Entry points: `minloc1_4_r17`, `mminloc1_4_r17`, `sminloc1_4_r17`.
- Descriptors: `gfc_array_r17` source, `gfc_array_i4` result, `gfc_array_l1` mask, and `index_type` arrays for traversal state.
- Runtime helpers: `GFC_DESCRIPTOR_RANK/EXTENT/STRIDE`, `GFC_DIMENSION_SET`, `GFC_DESCRIPTOR_SIZE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.
- Floating-point state: `GFC_REAL_17 minval`, `GFC_INTEGER_4 result`, and masked-path `result2` under `GFC_REAL_17_QUIET_NAN`.

## Control Flow
- `minloc1_4_r17` validates `DIM`, projects the result descriptor by removing the reduced axis, allocates the result buffer when needed, and walks all other slices using explicit counters and strides.
- The inner loop advances along the reduced dimension and uses `back` to choose between first-minimum and last-minimum tie handling.
- `mminloc1_4_r17` normalizes supported logical masks to logical(1), checks extent equality when bounds checking is enabled, and suppresses output to zero when no masked element is true.
- `sminloc1_4_r17` forwards to the unmasked implementation when the scalar mask is absent or true, and otherwise writes zero across the result array.

## Dependencies
- Compiles only under `HAVE_GFC_REAL_17` and `HAVE_GFC_INTEGER_4`.
- Depends on `libgfortran.h` and `<assert.h>`.
- Uses `GFC_REAL_17_INFINITY/HUGE` and optional `GFC_REAL_17_QUIET_NAN` feature macros.

## Integration Points
- Exported for libgfortran's ABI surface implementing lowered `MINLOC` calls on this extended real kind.
- Matches the generated control pattern used across other real kinds, which keeps the runtime calling convention consistent.
- Tied to global runtime descriptor validation and optional bounds checking.

## Risks
- `REAL(17)` is highly target-specific, so both availability and semantics can vary across platforms.
- NaN fallback behavior is macro-driven and therefore a likely source of platform divergence.
- The file is generated code, so local manual changes risk being overwritten or leaving sibling variants inconsistent.

## Test/Build Signals
- Build success is determined by the feature guard and successful symbol export.
- Runtime safety signals include dimension validation, return-rank checks, mask-size validation, and optional extent equality checks.
- There is no local test harness in the file.
