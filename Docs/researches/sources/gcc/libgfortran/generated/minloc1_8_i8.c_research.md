# Research: sources/gcc/libgfortran/generated/minloc1_8_i8.c

## Purpose
This generated unit implements `MINLOC` for `INTEGER(8)` source arrays with `INTEGER(8)` result locations. It is the signed 64-bit specialization of the rank-reducing `minloc1_8_*` runtime family and includes unmasked, array-masked, and scalar-masked entry points.

## Important APIs/data structures
- Exported functions:
  - `minloc1_8_i8`
  - `mminloc1_8_i8`
  - `sminloc1_8_i8`
- Runtime descriptors:
  - `gfc_array_i8` is used for both the source array and the result array type, but with different semantic roles.
  - `gfc_array_l1` carries array masks.
- Support mechanisms:
  - descriptor access macros for rank/extents/strides
  - `GFC_DIMENSION_SET` and `xmallocarray` for return-array setup
  - `runtime_error`, `bounds_ifunction_return`, `bounds_equal_extents`
  - `GFOR_POINTER_TO_L1` for logical mask normalization

## Control flow
- `minloc1_8_i8` reduces the selected dimension out of the input descriptor, allocates or validates the destination descriptor, and iterates slice-by-slice through the remaining rank.
- For each slice, it scans the reduced `INTEGER(8)` line and records the 1-based position of the minimum element, returning `0` when the reduced extent is empty.
- `back` changes tie resolution from first minimum to last minimum.
- The implementation uses `GFC_INTEGER_8_INFINITY` or `GFC_INTEGER_8_HUGE` as an initial sentinel and supports the optional `GFC_INTEGER_8_QUIET_NAN` branch used by the generator’s numeric comparison template.
- `mminloc1_8_i8` performs the same reduction while traversing a conforming mask array in lockstep. Elements with false mask values are ignored; slices with no selected element yield `0`.
- `sminloc1_8_i8` is the scalar-mask adapter and either delegates to the base implementation or fills the whole output with zeroes.

## Dependencies
- Compile-time guards: `HAVE_GFC_INTEGER_8` for both source availability and result kind support.
- Shared libgfortran descriptor ABI and allocation/runtime-error helpers.
- Optional support macros for logical width 16 and sentinel/quiet-NaN handling.

## Integration points
- Front-end-generated code for `MINLOC` over `INTEGER(8)` arrays uses these entry points when reducing to kind-8 positions.
- This specialization is structurally identical to the other numeric generated files, which makes it a representative template instance for signed integer reductions.
- It depends on the caller to pass a valid descriptor and appropriate `DIM` metadata.

## Risks
- Because both source and destination use `gfc_array_i8`, misuse at call sites could be subtle if descriptor roles are mixed up.
- Large, strided, or sectioned arrays stress the pointer arithmetic in `count[]`/stride iteration.
- The numeric generator’s `QUIET_NAN` path is unusual for integer types and is configuration-dependent, so rare target combinations deserve attention.
- Unsupported logical mask kinds terminate with a runtime error.

## Test/build signals
- Strong signals are runtime tests covering:
  - simple and strided `INTEGER(8)` reductions,
  - `BACK` tie behavior,
  - array-mask slices with no true values,
  - false scalar-mask zero filling,
  - bounds-check diagnostics for descriptor rank and extent mismatches.
