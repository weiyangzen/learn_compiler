# Research: sources/gcc/libgfortran/generated/sum_c16.c

## Purpose
Implements the `SUM` intrinsic specialization for `GFC_COMPLEX_16`, covering unmasked, array-masked, and scalar-masked reductions. It reduces one source dimension and returns a rank-minus-one result descriptor.

## Important APIs/data structures
The exported entry points are `sum_c16`, `msum_c16`, and `ssum_c16`, all based on `gfc_array_c16` descriptors, with mask support via `gfc_array_l1` and `GFC_LOGICAL_4`. The implementation uses descriptor rank/extent/stride metadata, `GFC_DESCRIPTOR_STRIDE_BYTES`, `GFOR_POINTER_TO_L1`, `bounds_ifunction_return`, `bounds_equal_extents`, `xmallocarray`, `runtime_error`, and `compile_options.bounds_check`.

## Control flow
`sum_c16` validates the requested reduction dimension, derives result extents by omitting that dimension, allocates or verifies the destination descriptor, and sums along the removed axis for each remaining coordinate tuple. `msum_c16` delegates to `sum_c16` if the mask is null, otherwise converts the logical mask representation and accumulates only masked-in elements; `ssum_c16` either delegates to the plain path or zero-fills the result when the scalar mask is false.

## Dependencies
Depends on `libgfortran.h` and is compiled only when `HAVE_GFC_COMPLEX_16` is defined, again through a redundant duplicated guard expression. The mask logic relies on the logical-conversion helpers provided by the runtime header.

## Integration points
This file is the complex(kind=16) reduction backend in libgfortran’s generated `SUM` family. It integrates with lowered intrinsic calls that use plain reduction, logical array masks, or scalar mask conditions.

## Risks
The masked array path is the main complexity hotspot because it combines source strides, mask byte strides, logical-kind normalization, and result descriptor traversal. Rank/extent mismatches in a preallocated destination or malformed mask descriptors can cause runtime failures or silent wrong answers if checks are disabled.

## Test/build signals
The implementation fits the generated family pattern and therefore benefits from template consistency. There are no in-file tests, so the useful signals are successful guarded compilation and reduction regressions for complex(kind=16) arrays with and without masks.
