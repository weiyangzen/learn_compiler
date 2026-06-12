# Research: sources/gcc/libgfortran/generated/sum_c10.c

## Purpose
Implements the `SUM` intrinsic specialization for `GFC_COMPLEX_10` arrays, including unmasked, array-masked, and scalar-logical-masked entry points. It reduces a complex(kind=10) array along one dimension and returns an array whose rank is one less than the source.

## Important APIs/data structures
The file exports `sum_c10`, `msum_c10`, and `ssum_c10`, all operating on `gfc_array_c10` descriptors, with `msum_c10` additionally taking a `gfc_array_l1 *mask` and `ssum_c10` taking `GFC_LOGICAL_4 *mask`. It depends on descriptor rank/extent/stride helpers, `bounds_ifunction_return`, `bounds_equal_extents`, `GFOR_POINTER_TO_L1`, `GFC_DESCRIPTOR_STRIDE_BYTES`, `xmallocarray`, `runtime_error`, and `compile_options.bounds_check`.

## Control flow
`sum_c10` validates the reduction dimension, derives the result extents by dropping that dimension, allocates or checks the destination descriptor, and then iterates over the unreduced coordinates while summing the chosen source dimension. `msum_c10` reuses `sum_c10` when the mask is null, otherwise it validates mask kind and extents and accumulates only elements whose logical mask entry is true; `ssum_c10` either delegates to `sum_c10` when the scalar mask is null/true or fills the result with zeros when the scalar mask is false.

## Dependencies
Depends on `libgfortran.h` and is compiled when `HAVE_GFC_COMPLEX_10` is defined; the guard is written redundantly as `&& defined (HAVE_GFC_COMPLEX_10)`. The implementation also assumes the runtime logical-mask conversion helpers are available through the main header.

## Integration points
This file is the complex(kind=10) member of libgfortran’s generated reduction family for `SUM`. It sits on the intrinsic lowering path for plain reductions, elementwise logical mask arrays, and scalar mask shortcuts.

## Risks
Dimension validation and rank-drop descriptor construction are the key semantic points, and mistakes there would corrupt result shape. The masked path adds extra risk around logical-kind normalization and byte-stride handling, especially when bounds checking is disabled or mask descriptors are malformed.

## Test/build signals
The source is clearly generated and consistent with libgfortran reduction templates. There are no file-local tests, so confidence comes from guarded builds and Fortran regression tests for complex(kind=10) reductions with plain, array-mask, and scalar-mask forms.
