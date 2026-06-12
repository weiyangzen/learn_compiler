# Research: sources/gcc/libgfortran/generated/minloc1_4_m4.c

## Purpose
Generated libgfortran implementation of `MINLOC` for `gfc_array_m4` unsigned integer arrays, returning `INTEGER(4)` indices along the reduced axis. It supports unmasked, array-masked, and scalar-masked variants.

## Important APIs/Data Structures
- Entry points: `minloc1_4_m4`, `mminloc1_4_m4`, `sminloc1_4_m4`.
- Descriptors: `gfc_array_m4` source, `gfc_array_i4` result, `gfc_array_l1` mask, plus `index_type` stride and extent arrays.
- Runtime helpers: `GFC_DESCRIPTOR_RANK/EXTENT/STRIDE`, `GFC_DIMENSION_SET`, `GFC_DESCRIPTOR_SIZE`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `xmallocarray`, `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`.
- Numeric state: `GFC_UINTEGER_4 minval`, `GFC_INTEGER_4 result`, and masked-path `result2` when `GFC_UINTEGER_4_QUIET_NAN` is defined.

## Control Flow
- `minloc1_4_m4` validates `DIM`, builds the result descriptor by skipping that dimension, allocates `retarray` on first use, and traverses all outer slices using `count[]`.
- The reduced-dimension loop compares candidates at descriptor-defined strides and applies `back` to tie handling.
- `mminloc1_4_m4` converts logical masks to a normalized logical(1) pointer view, checks extents under bounds checking, and suppresses all output to zero when a slice has no true mask bits.
- `sminloc1_4_m4` delegates to `minloc1_4_m4` for true or absent scalar masks and zero-fills otherwise.

## Dependencies
- Compiles only when `HAVE_GFC_UINTEGER_4` and `HAVE_GFC_INTEGER_4` are defined.
- Depends on `libgfortran.h` and `<assert.h>`.
- Uses `GFC_UINTEGER_4_INFINITY/HUGE` and optional `GFC_UINTEGER_4_QUIET_NAN` macros.

## Integration Points
- Exported as part of libgfortran's ABI for transformed `MINLOC` calls.
- Matches the common generated reduction template used across signed, unsigned, and real element kinds.
- Relies on runtime descriptor correctness and optional bounds checking for safety.

## Risks
- The unsigned 4-byte source kind is easy to confuse with the result kind, but the values and returned indices are distinct data paths.
- Runtime mask normalization can fail on unusual logical storage sizes.
- Shared generated logic means local fixes should normally be made in the template source, not by hand here.

## Test/Build Signals
- Build signal is the feature guard plus exported symbols.
- Runtime safety signals include dimension validation, return-rank checks, logical mask-size checks, and optional extent verification.
- The file has no standalone tests.
