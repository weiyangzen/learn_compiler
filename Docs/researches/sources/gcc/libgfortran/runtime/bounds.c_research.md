# Research: sources/gcc/libgfortran/runtime/bounds.c

## Purpose
Provides shared libgfortran runtime helpers for array shape validation and logical-mask counting. The code centralizes bounds and size checks used by generated intrinsic support paths so the front end does not duplicate this logic in every caller.

## Important APIs/data structures
- `bounds_iforeach_return(array_t *retarray, array_t *array, const char *name)`: validates that a rank-1 return array from location-style intrinsics has extent equal to the source rank.
- `bounds_ifunction_return(array_t *a, const index_type *extent, const char *a_name, const char *intrinsic)`: checks computed extents for arrays returned by helpers generated from `ifunction.m4`.
- `bounds_equal_extents(array_t *a, array_t *b, ...)` and `bounds_reduced_extents(array_t *a, array_t *b, int which, ...)`: compare descriptors for same-rank and reduced-rank results.
- `count_0(const gfc_array_l1 *array)`: counts true values in a logical descriptor, normalizing different logical kinds with `GFOR_POINTER_TO_L1`.
- Core descriptor macros are the main data model: `GFC_DESCRIPTOR_RANK`, `GFC_DESCRIPTOR_EXTENT`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFC_DESCRIPTOR_SIZE`, plus `size0`.

## Control flow
- The bounds functions first derive rank/size metadata from descriptors, then split on zero-sized versus non-empty arrays to produce clearer diagnostics.
- On mismatch they call `runtime_error(...)` immediately; there is no recovery path.
- `count_0` validates supported logical element sizes, collects strides/extents for each dimension, returns early for non-positive extents, then walks the descriptor with a manual multidimensional counter.

## Dependencies
- Includes `libgfortran.h` and `assert.h`.
- Relies on runtime error helpers `runtime_error` and `internal_error`.
- Uses libgfortran descriptor and logical-kind macros heavily; this file is not standalone.

## Integration points
- Consumed by intrinsic implementations that need postcondition checking on descriptor results, especially foreach/location and unpack-related paths.
- `count_0` is explicitly noted as a runtime fallback for bounds checking around `unpack` when the front end does not inline equivalent logic.

## Risks
- Error text is user-visible and tightly coupled to intrinsic semantics; changing wording or conditions can affect tests.
- `count_0` assumes descriptor rank metadata and stride math are valid; corrupted descriptors can cause bad memory traversal.
- Unsupported logical kind sizes intentionally trigger `internal_error`, making ABI drift or descriptor layout changes high impact.

## Test/build signals
- No local test hooks exist in the file.
- Behavior is best covered by libgfortran intrinsic tests that exercise shape mismatch diagnostics, zero-sized arrays, and logical-mask `unpack`/counting behavior.
- The direct use of `assert` and `runtime_error` indicates both debug-only and release-visible failure modes.
