# Research: sources/gcc/libgfortran/generated/minloc1_8_m8.c

## Purpose
This generated source implements `MINLOC` for `GFC_UINTEGER_8` arrays, returning `INTEGER(8)` positions along the reduced dimension. It is the unsigned 64-bit member of the `minloc1_8_*` family and provides unmasked, array-masked, and scalar-masked entry points.

## Important APIs/data structures
- Exported functions:
  - `minloc1_8_m8`
  - `mminloc1_8_m8`
  - `sminloc1_8_m8`
- Descriptor types:
  - `gfc_array_m8`, `gfc_array_i8`, `gfc_array_l1`
- Core helper APIs:
  - rank/extent/stride descriptor accessors
  - `GFC_DIMENSION_SET`
  - `xmallocarray`
  - `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`
  - `GFOR_POINTER_TO_L1`

## Control flow
- `minloc1_8_m8` validates the requested reduction dimension, computes per-dimension traversal state, and allocates or validates the output descriptor.
- It then iterates over every slice of the unreduced dimensions and scans the reduced `GFC_UINTEGER_8` elements to find the minimum value’s 1-based index.
- The `back` flag changes tie handling from front-biased to back-biased selection.
- Comparison state starts from `GFC_UINTEGER_8_INFINITY` or `GFC_UINTEGER_8_HUGE`, and the generated numeric template may also include `GFC_UINTEGER_8_QUIET_NAN` handling.
- `mminloc1_8_m8` layers on array-mask traversal using byte strides and a normalized logical-1 pointer. It writes `0` for slices where every mask element is false.
- `sminloc1_8_m8` reuses the unmasked path for true masks and otherwise zero-fills the result array.

## Dependencies
- `HAVE_GFC_UINTEGER_8` and `HAVE_GFC_INTEGER_8`.
- Shared descriptor/runtime helpers from libgfortran.
- Optional logical-16 support and target-specific sentinel macros.

## Integration points
- Called from lowered `MINLOC` expressions over unsigned 8-byte arrays.
- Closely parallels the signed `i8` specialization, differing in source type and comparison macros.
- Uses global `compile_options.bounds_check` to decide whether to enforce extra descriptor validation.

## Risks
- Since source and result location kinds are both 8 bytes, descriptor confusion is possible if callers mix semantic roles.
- Stride-heavy iteration can conceal generator or caller metadata bugs.
- Unsupported logical mask widths abort at runtime.
- Rarely exercised unsigned paths may lag behind more common signed/real coverage.

## Test/build signals
- Meaningful checks:
  - `MINLOC` on unsigned 64-bit arrays with sections and non-unit strides,
  - `BACK` tie cases,
  - array masks with no selected element,
  - scalar false-mask outputs,
  - bounds-check runs for shape mismatch diagnostics.
