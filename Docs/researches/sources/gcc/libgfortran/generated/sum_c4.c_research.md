# Research: sources/gcc/libgfortran/generated/sum_c4.c

## Purpose
Implements the `SUM` intrinsic specialization for `GFC_COMPLEX_4` arrays, with plain reduction, array-mask reduction, and scalar-mask reduction entry points. It reduces one dimension of the source and returns a rank-minus-one complex(kind=4) result array.

## Important APIs/data structures
The file exports `sum_c4`, `msum_c4`, and `ssum_c4`, all using `gfc_array_c4` descriptors, with masks represented as `gfc_array_l1` or `GFC_LOGICAL_4`. It depends on descriptor rank/extent/stride helpers, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFOR_POINTER_TO_L1`, `bounds_ifunction_return`, `bounds_equal_extents`, `xmallocarray`, `runtime_error`, and `compile_options.bounds_check`.

## Control flow
`sum_c4` validates the reduction dimension, derives the output extents by omitting that dimension, allocates or checks the result descriptor, and then accumulates the complex values along the reduced axis for each remaining coordinate tuple. `msum_c4` delegates to the plain path when the mask is null, otherwise it normalizes the logical mask representation and sums only values whose mask entry is true; `ssum_c4` delegates when the scalar mask is null or true and otherwise zero-initializes every result element.

## Dependencies
Depends on `libgfortran.h` and is compiled only when `HAVE_GFC_COMPLEX_4` is defined, via a redundant duplicated guard. The masked implementation also depends on runtime helpers for logical-kind conversion and descriptor-based bounds checking.

## Integration points
This is the complex(kind=4) member of libgfortran’s generated `SUM` family and serves lowered Fortran reductions with or without masks. It integrates with the descriptor ABI used across libgfortran array intrinsics.

## Risks
The rank-drop shape calculation and the masked traversal are the most error-prone parts of the implementation. A malformed mask descriptor, unexpected logical kind, or inconsistent destination descriptor can produce runtime errors or, without checks, incorrect reductions.

## Test/build signals
The file is generated and structurally uniform with neighboring `SUM` specializations. There are no local tests here, so confidence has to come from successful builds and intrinsic regression coverage for complex(kind=4) `SUM`, especially array-mask and scalar-mask cases.
