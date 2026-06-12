# Research: sources/gcc/libgfortran/generated/minloc1_8_m4.c

## Purpose
This unit implements the generated `MINLOC` reduction for `GFC_UINTEGER_4` source arrays, returning `INTEGER(8)` location arrays. It includes the plain algorithm and both mask-handling entry points.

## Important APIs/data structures
- Exported functions:
  - `minloc1_8_m4`
  - `mminloc1_8_m4`
  - `sminloc1_8_m4`
- Descriptor types:
  - `gfc_array_m4`, `gfc_array_i8`, `gfc_array_l1`
- Shared infrastructure:
  - `GFC_DESCRIPTOR_*` macros
  - `GFC_DIMENSION_SET`, `xmallocarray`
  - `runtime_error`
  - `bounds_ifunction_return`, `bounds_equal_extents`
  - `GFOR_POINTER_TO_L1`

## Control flow
- The unmasked entry point converts the requested dimension to zero-based form, validates it, computes reduced-axis length/stride, and shapes the result descriptor to drop that axis.
- It performs an outer iteration over retained coordinates and an inner scan over the `GFC_UINTEGER_4` values on the reduced axis.
- The stored result is the 1-based position of the minimum value, or `0` for empty reduced lengths.
- Tie resolution depends on the `back` flag. Comparison initialization comes from `GFC_UINTEGER_4_INFINITY` or `GFC_UINTEGER_4_HUGE`, with optional `QUIET_NAN` handling.
- `mminloc1_8_m4` adds lockstep array-mask traversal, mask normalization to `LOGICAL(1)`, and zero results when no masked element participates.
- `sminloc1_8_m4` short-circuits to the base routine for true masks and otherwise fills the destination array with zeros after descriptor setup.

## Dependencies
- Build macros: `HAVE_GFC_UINTEGER_4` and `HAVE_GFC_INTEGER_8`.
- libgfortran descriptor ABI, allocation, and error-reporting helpers.
- Optional support for logical-16 masks and quiet-NaN-style generator hooks.

## Integration points
- Used by front-end lowering for `MINLOC` over unsigned 4-byte arrays.
- Shares its structure with the rest of the generated numeric `minloc1_8_*` specialization matrix.
- Depends on shared bounds-check machinery to verify caller-provided result and mask descriptors.

## Risks
- Incorrect strides on non-contiguous array sections would produce silent wrong answers unless higher-level tests catch them.
- The generator’s unsigned comparison template must stay aligned with the runtime type macros.
- Array-mask mismatches are diagnosed only when bounds checking is enabled.
- Result arrays are allocated lazily, so callers that preallocate descriptors incorrectly receive runtime failures rather than automatic reshaping.

## Test/build signals
- Useful signals include:
  - reductions over unsigned 4-byte arrays with nontrivial shapes,
  - first-vs-last tie verification through `BACK`,
  - mask cases with sparse true entries and all-false slices,
  - false scalar-mask zero filling,
  - checked builds for shape diagnostics.
