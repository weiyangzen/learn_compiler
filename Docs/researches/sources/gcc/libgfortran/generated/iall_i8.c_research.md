# Research: sources/gcc/libgfortran/generated/iall_i8.c

## Purpose
Supplies the `INTEGER(8)` specialization of the `IALL` intrinsic. It reduces one dimension by bitwise AND and emits a reduced-rank `INTEGER(8)` result array.

## Important APIs/Data Structures
- `iall_i8`, `miall_i8`, `siall_i8`.
- `gfc_array_i8` for source and destination descriptors.
- `gfc_array_l1` for optional logical-array masks.
- Descriptor accessors, allocation, and bounds-check helpers from `libgfortran.h`.

## Control Flow
The plain reducer validates the target dimension, computes reduction length and stride, constructs reduced-rank traversal metadata for the remaining axes, allocates or validates the result descriptor, and iterates slice-by-slice. Each slice starts with an all-ones `GFC_INTEGER_8` accumulator and ANDs every element from the reduced axis into it before storing the result. If the reduced extent is empty, the routine writes `0` for that slice.

The masked reducer performs the same slice traversal but includes only elements whose aligned logical mask values are true. The scalar-mask reducer either delegates to `iall_i8` or, when the mask is false, allocates/validates the reduced result and fills it with zeros.

## Dependencies
Depends on `libgfortran.h` and `HAVE_GFC_INTEGER_8`. The file reuses the shared runtime's descriptor model, logical normalization, allocation, and error-reporting functions.

## Integration Points
This is one of the generated integer reduction back ends used by front-end lowered `IALL` calls. It shares ABI and structure with the `i1/i2/i4/i16` variants.

## Risks
Descriptor correctness and noncontiguous stride handling are the main runtime assumptions. The generator has also left in `HAVE_BACK_ARG` branches that look irrelevant to `IALL`, hinting that build behavior could become fragile if those macros were toggled unexpectedly.

## Test/Build Signals
Compilation is conditional on `#if defined (HAVE_GFC_INTEGER_8) && defined (HAVE_GFC_INTEGER_8)`. The presence of `bounds_ifunction_return`, `bounds_equal_extents`, and `export_proto` shows both runtime validation support and ABI exposure.
