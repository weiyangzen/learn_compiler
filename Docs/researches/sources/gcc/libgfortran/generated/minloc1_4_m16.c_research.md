# Research: sources/gcc/libgfortran/generated/minloc1_4_m16.c

## Purpose
Generated libgfortran implementation of `MINLOC` for `gfc_array_m16` unsigned integer arrays, returning `INTEGER(4)` indices. The file implements unmasked, array-masked, and scalar-masked entry points.

## Important APIs/Data Structures
- Entry points: `minloc1_4_m16`, `mminloc1_4_m16`, `sminloc1_4_m16`.
- Descriptors: `gfc_array_m16` source, `gfc_array_i4` result, `gfc_array_l1` mask, and `index_type` work arrays.
- Runtime helpers: `GFC_DESCRIPTOR_RANK/EXTENT/STRIDE`, `GFC_DIMENSION_SET`, `GFC_DESCRIPTOR_SIZE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.
- Numeric state: `GFC_UINTEGER_16 minval`, `GFC_INTEGER_4 result`, and masked-path `result2` under `GFC_UINTEGER_16_QUIET_NAN`.

## Control Flow
- `minloc1_4_m16` validates the requested dimension, computes the lower-rank result descriptor, lazily allocates the output, and traverses every unreduced slice with an odometer-style loop.
- The inner scan advances by the reduced-axis stride and chooses first or last equal minima based on `back`.
- `mminloc1_4_m16` normalizes array-mask storage to logical(1), rejects unsupported logical sizes, checks mask extents when bounds checking is active, and yields zero when no masked element is present in a slice.
- `sminloc1_4_m16` either delegates to `minloc1_4_m16` or writes zeros everywhere, depending on the scalar mask value.

## Dependencies
- Compiles only under `HAVE_GFC_UINTEGER_16` and `HAVE_GFC_INTEGER_4`.
- Depends on `libgfortran.h` and `<assert.h>`.
- Uses `GFC_UINTEGER_16_INFINITY/HUGE` and optional `GFC_UINTEGER_16_QUIET_NAN` macros.

## Integration Points
- Exported for front-end lowered `MINLOC` calls over 16-byte unsigned data.
- Shares the same generated reduction skeleton as the other unsigned, signed, and real specializations.
- Integrates with global runtime descriptor validation and bounds checks.

## Risks
- `UINTEGER(16)` support is target-sensitive, so availability can vary across toolchains and architectures.
- The file returns 4-byte indices despite operating on a wide source type, which may not match callers expecting a wider location kind.
- Any template bug in mask traversal or tie-breaking likely repeats across adjacent generated files.

## Test/Build Signals
- Build success is gated by the feature macros and ABI symbol export.
- Runtime signals come from dimension validation, return-rank checks, logical mask-size checks, and optional extent equality verification.
- No standalone tests are embedded in the file.
